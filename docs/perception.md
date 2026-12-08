# Perception

Vision 인식 파이프라인의 설계 근거와, 실제로 겪은 회귀·롤백 서사.
튜토리얼이 아니라 결정 기록 (decision log) 이다.

읽는 순서:
1. 흐름 요약 (capture → inference → perception → control)
2. YOLOv11n + TensorRT 선택과 **FP32 강제** 배경
3. label_map 진화 (5 → 7 → 6 → 7 → 실제로 뭐가 됐나)
4. safe_bird 오탐 회귀 서사 — 데이터 문제를 코드로 회피하다가 나온 hack 들
5. Tracker + Policy + runtime tuning
6. **v1.1 (2026-11)**: 입력 1280 전환과 r5 → r6 — [§8](#8-v11--입력-1280-r5--r6-2026-1011)

---

## 1. 흐름

```
V4L2 (USB webcam)
  │  640×480 BGR uint8
  ▼
bd-capture ── SHM 슬롯 write + FrameReadyEvent PUB ──┐
  │                                                  │
  │  gRPC bidi (frame ref)                           │
  ▼                                                  ▼
bd-inference ── TRTBackend (YOLOv11n .engine)     bd-recorder (ring buffer attach)
  │  boxes: [cx,cy,w,h,conf,cls] per anchor
  │  → letterbox 역변환 → NMS → InferenceBox 리스트
  ▼
inference.raw (ZMQ 5556)
  ▼
bd-perception
  │  1) map_cls(cls_id) → domain label (harmful_bird / safe_bird / drop)
  │  2) conf filter (runtime KV)
  │  3) IoU greedy tracker (track_id 부여, class_history 다수결)
  │  4) policy.pick_primary(tracks) — threat_score + hysteresis
  │  5) DetectionEvent (모든 트랙) + TargetEvent (primary 1개) PUB
  ▼
perception.detection (5557)  ─→ recorder (DB) · api (UI/WS)
perception.target    (5557)  ─→ control (PTZ 자동 추적)
perception.track_lost (5557) ─→ recorder (chase_outcome 마킹)
```

BBox 좌표는 **원본 프레임 픽셀 좌표**. letterbox → 캔버스 픽셀 → 원본 픽셀 역변환을
inference 단계에서 완료해 perception 은 원본 좌표만 다룬다.

---

## 2. YOLOv11n · TensorRT · FP32

### 왜 YOLOv11n

Legacy 는 RTDETR-l 을 썼다. Jetson Orin Nano 15 W 모드에서 30 fps 을 못 낸다 (40+ ms/frame,
게다가 FP16 export 가 numeric 이상). 다음 후보:

- **RTDETR** — small SOTA, 그러나 export 안정성 낮음
- **YOLOv8n** — 안정적, 다만 새 (작은 객체) 에 anchor 튜닝 부담
- **YOLOv11n** ← 채택. Anchor-free head, `ultralytics` 공식 지원, ONNX export 검증됨

YOLOv11n TRT FP32 로 15 fps 안정. FP16 은 아래 이유로 포기.

### FP32 강제 (5+ class)

**증상**: YOLOv11n 5-class (crow/magpie/pigeon/sparrow/others) 를 FP16 으로 export 하면
inference 통계에서 `max_score > 0.99` 가 anchor 다수에 걸림 (실제로는 새가 없는데). NMS
후에도 저품질 박스가 대량 잔존.

**원인**: 5 개 class score 를 다 sigmoid 통과시키면 logits 이 조금만 커도 FP16 mantissa 가
1.0 에 saturate. 2-class 는 여유가 있는데 5+ class 에선 배경 anchor 도 1.0 으로 붙어버림.

**fix**: `trtexec` 에서 `--fp16` 제거. 지연은 30 → 60 ms 로 증가하지만 유의미한 오탐이
사라짐. `apps/inference/src/bd_inference/backends/trt.py` 는 FP16/FP32 자동 감지, 5+ class
엔진 배포 시엔 FP32 만 사용.

### TRT wrapper 특징 (`backends/trt.py`)

- **출력 kind 자동 판별** — `(1, queries, 6)` 는 RTDETR, `(1, 4+nc, anchors)` 는 YOLO.
  같은 wrapper 로 두 계열 모두 동작
- **letterbox 파라미터 재사용** — preprocess 에서 만든 `(r, top, left)` 를 postprocess 로
  전달해 캔버스 → 원본 좌표 역변환
- **디버그 sampling** — 30 프레임마다 raw score 분포를 로그 (`max_score`, `cnt_gt_50`,
  `cnt_gt_25`, `cnt_gt_10`, `bbox_max`). "사진 · 저신뢰 장면" 진단에 필수 — 사용자가
  "왜 안 잡혀요" 라고 물을 때 raw 값을 즉시 볼 수 있다
- **GPU 메모리 재사용** — host buffer + device buffer 를 init 에서 한 번 할당, 매 프레임
  재사용

### Dummy 백엔드

`--backend dummy --empty-detections` 로 시작하면 빈 결과만 발행. 이유:
- 카메라 없는 노드에서 나머지 파이프라인만 스모크 테스트
- 모델 파일 부재 (compose 첫 부팅 직후) 시 컨테이너 crash 방지
- `BD_INFERENCE_EXTRA_ARGS` env 를 채우기 전까지 default 상태

---

## 3. label_map 진화

`apps/perception/src/bd_perception/mapping.py` 에 6 종류의 매핑이 살아있다. 이력을 삭제
하지 않는 이유는 롤백 편의 — compose `--label-map` 인자 하나로 즉시 이전 모델로 돌아갈
수 있어야 한다.

| ver | class 수 | 라벨 | mAP50 | 상태 |
|---|---|---|---|---|
| legacy | 3 | harmful_bird / non_harmful_bird / non_bird | — | RTDETR (참조용) |
| r1 (v1) | 5 | crow / magpie / others / pigeon / sparrow | 0.839 | 안정, bulbul 없음 |
| r2 (v2) | 7 | crow / magpie / pigeon / sparrow / bulbul / others / safe_bird | — | safe_bird 오탐 회귀 |
| r3 (v3) | 6 | crow / magpie / pigeon / sparrow / bulbul / others | — | 감지 성능 저조 롤백 |
| r4 (v4) | 7 | (r2 와 동일 라벨, 200 epoch 재학습) | 미미한 개선 | v1.0 배포 (2026-07) |
| r5 | 7 | (동일 라벨, 현장셋 + 웹셋 합본, r4 에서 fine-tune) | 0.848 | 미배포 — 배경 오탐 회귀 |
| r6 | 7 | (동일 라벨, 웹셋의 others 이미지 제외 + 현장 배경 음성) | 0.818 | **현 배포** (2026-11, 1280 입력) |

r5·r6 의 mAP50 은 r4 와 같은 현장 검증셋 기준이다 (같은 기준에서 r4 는 0.775).
경위는 [§8](#8-v11--입력-1280-r5--r6-2026-1011).

`species7` 매핑 (SPECIES_7_LABEL_MAP) 은:
```
0: harmful_bird (crow)     4: harmful_bird (bulbul)
1: harmful_bird (magpie)   5: harmful_bird (others)
2: harmful_bird (pigeon)   6: safe_bird
3: harmful_bird (sparrow)
```

`species_map` (SpeciesMap) 은 별도 — UI 종별 표시와 종별 천적음 매핑에만 쓴다. 도메인
라벨 (harmful/safe) 은 방제 정책, 종 이름은 표시 정책 — 분리해야 정책 변경이 다른 하나에
안 새어들어감.

### `--label-map` 선택 방식

compose 의 `command:` 에 `--label-map species7`. 다른 옵션 (`species6`, `species5`,
`legacy3`, `binary2`, `binary1`) 도 그대로 남아 있음. TRT 엔진 교체 후 컨테이너 재시작만
으로 이전 모델로 롤백 가능.

### ontology.yaml vs label_map 분리

`data/ontology/birds.v1.yaml` 은 UI 표시 (`kr`, `color`, `predator_sound`) 와 audio 매핑
소스. **perception 은 이 yaml 을 읽지 않는다**. `--label-map` 인자로 code-defined 매핑을
쓴다. 이유:

- yaml 은 6-class 지향 상태이고 실 배포 엔진은 7-class → yaml 로 넘기면 cls 6 을
  label_map miss 로 skip 하는 회귀 위험이 있음
- yaml 편집이 UI 에서 실시간 발생 (predator_sound 매핑 편집) → yaml 파싱 실패 시 트래킹이
  통째로 죽으면 곤란

교훈: 서비스 layer 마다 자기가 감당할 수 있는 source of truth 만 참조해야 한다.

---

## 4. safe_bird 오탐 회귀 서사

이 서사는 **데이터 문제를 코드로 회피하려다 실패한 기록** 이다.

### 시작: r2 (7-class, safe_bird 도입)

협력 라벨링 팀이 Label Studio 에서 "이 새는 잡지 마세요" (백로 · 제비 등) 를 `safe_bird`
로 라벨링. 학습 데이터에 처음으로 domain=safe_bird 양성 사례가 들어감.

r2 배포 직후 **까마귀 정지 사진을 66–92% confidence 로 `safe_bird` 로 오분류**. Field
detection 도 마찬가지 — crow track 이 safe_bird 로 다수결 flip.

원인 후 검증:
- 학습 데이터의 safe_bird 사례 수가 harmful 대비 소수 · 배경 다양성 부족
- 몇몇 사진의 crow 가 실은 라벨러 판단으로 "회색 계열이면 safe" 로 마킹된 것 (라벨링
  가이드 부족)

### 시도 1: threshold 상향

Perception `min_confidence` 를 0.5 → 0.7 로 slider 로 올렸다. safe_bird 오탐이 threshold 를
넘어버려서 무효. **모델이 자기 오탐에도 confidence 90+% 를 붙이면 threshold 는 못 막는다**.

### 시도 2: --exclude-labels 로 safe_bird 박스 drop (r3)

학습 스크립트에서 `--exclude-labels safe_bird` — safe_bird 박스만 학습 label 에서 제거,
이미지는 유지. 이렇게 하면 해당 영역이 자동으로 background 로 학습됨 (hard negative).

6-class 모델. safe_bird 오탐은 사라짐. 대신 **전반적 감지 성능 저하** — bulbul, others
같은 마이너 클래스 recall 이 눈에 띄게 떨어짐. safe_bird 를 지운 이미지들이 정보가 많은
샘플이었다는 뜻.

### 시도 3: ontology rename hack

r3 감지 저조라 r2 로 롤백. 그런데 배포 상태에서 safe_bird 라벨이 여전히 crow 를 흡수하는
문제가 남음. **임시 hack**: `birds.v1.yaml` 에서 `safe_bird.kr: "보호종"` → `"까마귀"` 로
변경. UI 표시상으로만 crow 로 라벨링 (사용자는 여전히 crow 로 인지 → 방제 진행). 도메인
매핑은 그대로 safe_bird 이라 방제 안 되는 문제가 여전. 실제로는 UI 색상만 crow 톤으로
바꾸는 정도의 임시 조치.

며칠 뒤 원복: `safe_bird.kr: "까마귀" → "보호종"`. 이 hack 은 근본 fix 가 아니라 심사
직전 상태의 임시 봉합.

### 최종 상태 (r4)

`species7` 매핑으로 되돌아감. r2 대비 200 epoch 재학습으로 미미한 개선. **safe_bird
오탐은 여전한 issue** 로 남음. 진짜 fix 는 데이터 정비:

- Safe 서브카테고리 (백로 / 제비 / 박새 등) 를 별도 라벨로 재라벨링
- 라벨링 가이드 재작성 (회색 계열 crow 는 여전히 crow)
- 새 데이터셋 정비 후 재학습

즉 **모델이 못하는 걸 파이프라인 튜닝으로 회피하려는 건 결국 실패한다**. 데이터로 돌아가
야 한다.

v1.1: safe 서브카테고리 재라벨링은 아직 하지 못했다. safe_bird 의 한글 표시는
"보호종" 에서 **"비유해조류"** 로 바꿨다.

### 왜 이 서사를 다 남겨두는가

`mapping.py` 의 6 개 매핑, `ontology.py` 의 v1/v2/v3 이력 주석, compose 의 `species7`
주석은 모두 이 서사의 산물. 이런 이력을 지우면 나중에 "왜 safe_bird 를 안 지웠지?" 같은
질문이 반복된다.

---

## 5. Tracker + Policy

### Tracker (`apps/perception/src/bd_perception/tracker.py`)

Legacy 는 `TargetManager` (Kalman + Hungarian + 5-component score) 를 썼다. Vision 노드에
얹기엔 코드 무거움 (~1000 LoC), 우리 케이스 (소수의 큰 객체, 5–15 fps) 엔 오버킬.

지금:
- **IoU greedy 매칭** — 매 프레임 (track, detection) pair 를 IoU 큰 순서로 그리디 배정
- **매칭된 track**: bbox/conf 업데이트, `lifetime_frames++`, `missing_frames=0`,
  `class_history`/`species_history` 누적
- **매칭 안 된 detection**: 새 track 스폰 (단조 증가 id)
- **매칭 안 된 track**: `missing_frames++`. `max_missing_frames=10` 초과시 폐기
- **`stable_class`**: `class_history` (maxlen 10) 의 다수결. 매 프레임 최신 대신 안정화
- **`species`**: 도메인 라벨과 대칭으로 `species_history` 다수결. 매 프레임 flip 방지
  (이 대칭이 없으면 "비둘기 태그 + 파란 crow 박스" 같은 UI 불일치 발생)

`Track.last_destroyed` 는 폐기 직전 상태를 유지한 채 리스트로 잡아둠 → pipeline 이 여기서
`TrackLostEvent` 발행 → recorder 가 최근 command 의 `chase_outcome` 마킹.

### Policy (`policy.py`)

`threat_score = w_proximity·proximity + w_size·size + w_persistence·persistence + w_confidence·conf`

기본 가중치 각각 0.3 / 0.2 / 0.2 / 0.3. Legacy 의 5 컴포넌트를 4 개로 축소 (`stability`
는 tracker 의 `stable_class` 로 흡수).

Primary target 선정 조건:
- `stable_class == harmful_bird`
- `lifetime_frames >= min_lifetime_frames` (기본 3, false-positive flash 차단)
- `threat_score >= min_threat_score` (기본 0.2, 원거리 저conf 차단)

**히스테리시스** (`switch_margin=0.15`): 기존 target 이 여전히 유효하면 challenger 는
`challenger.score > incumbent.score + margin` 을 넘어야 스위치. 매 프레임 최고점만 고르면
순간 conf 스파이크에 target 이 오락가락 → PTZ 가 흔들림. 히스테리시스로 안정.

### `adaptive_pixel_threshold`

PTZ 추적 정밀도 임계 (픽셀). 줌이 클수록 동일 픽셀 오차가 실세계에서 큰 각도. Legacy 에서
가져온 현장 검증값:
- zoom ≤ 2× → 15 px
- zoom ≤ 5× → 10 px
- zoom > 5× → 5 px

---

## 6. Runtime tuning KV

`bd-api` 의 슬라이더가 SQLite `runtime_state` 에 write, `bd-perception` 이 매 프레임
`_refresh_tuning()` 으로 read. WAL SELECT 는 마이크로초 단위라 5–30 Hz 부담 무시.

지원 key:
- `perc.min_confidence` — tracker 진입 전 detection conf 필터
- `perc.min_threat` — primary target 최소 threat_score
- `perc.min_lifetime` — primary target 최소 lifetime frames
- `perc.switch_margin` — target 스위치 히스테리시스

값이 변하면 `PolicyConfig` 를 `dataclass.replace` 로 새 인스턴스 교체. Frozen dataclass 라
race 가 없음 (다른 스레드가 예전 참조를 유지해도 안전).

이 패턴이 좋은 이유:
- 재시작 없이 field 에서 즉시 튜닝
- 재시작 후 값 유지 (DB 파일이라)
- 여러 서비스가 같은 패턴 공유 (audio playback cooldown, PTZ auto mode, clips enabled)

---

## 7. `TargetEvent` 는 왜 최대 1 개

Control 은 물리 액추에이터 하나 (레이저 + 단일 PTZ) 만 조작. 여러 target 을 발행하면 어느
쪽을 겨눌지 선택 로직이 control 로 넘어감. **선택은 vision 이 하고 control 은 실행만** —
관심사 분리.

두 대의 새가 있으면 primary 는 threat_score 가 높은 쪽 (보통 큰 · 가까운 · 오래 본
쪽). 놓친 track 은 target 이 소멸하면 즉시 challenger 로 승계.

`TrackLostEvent` 는 target 뿐 아니라 **모든 소멸 track** 에 대해 발행. Recorder 가 이
값으로 최근 명령의 결과 (`chase_outcome`) 를 소급 마킹 → KOLAS "탐지 → 방제 → 이탈" 시계열
증거 축적.

---

## 8. v1.1 — 입력 1280, r5 → r6 (2026-10~11)

### 8.1 작은 새는 임계값이 아니라 해상도 문제였다

연속 녹화([`recorder.md`](./recorder.md))가 생기자 운영 모델이 **놓친** 장면을 다시 볼
수 있게 됐다. 1280×720 프레임에서 약 25×30 px 로 지나간 까치가 있었다.

- 640 입력 엔진: 신뢰도 하한을 내려도 박스가 없다. letterbox 를 거치면 그 새는 가로
  세로가 절반이 된다.
- 같은 가중치를 1280 입력으로 내보낸 엔진: 잡는다.

![같은 프레임의 640 입력과 1280 입력](./img/input-640-vs-1280.jpg)

*같은 녹화 프레임. 1280 입력에서 이 까치는 신뢰도 0.66 으로 잡혔고, 구간 전체로는 0.52~0.66 이었다.*

| | 640 | 1280 |
|---|---|---|
| 추론 지연 p50 / p95 | 22 / 35 ms | 67 / 82 ms |

세그먼트를 엔진 경로만 바꿔 오프라인으로 돌리고 지연 p50/p95 를 같이 내는 스크립트
(`tools/offline_infer_segment.py`)로 쟀다. 운영 프레임률이 5 fps 라 67 ms 는 예산
안이다. 학습은 640 그대로 두고 **추론 입력만** 올렸다.

여기서 배운 것은 순서다. 미탐을 보면 먼저 임계값 슬라이더에 손이 간다. 하한을
내려도 후보조차 없으면 그건 임계값 문제가 아니다.

### 8.2 r5 — 점수는 올랐는데 배포하지 않았다

새 까마귀·비둘기 영상에서 유해조류로는 잡히는데 종이 틀렸다. 재학습 준비를 하다가
이력을 따라가 보니, 초기 5 종 모델이 쓰던 공개 웹 이미지셋(증강 포함 약 1.5 만 장)이
7 종으로 넘어간 뒤의 학습에는 들어가 있지 않았다. 학습 파이프라인을 라벨링 도구
export 전용으로 바꾸면서 빠진 것이다. 빼기로 결정한 기록은 없었다.

r5 는 현장 라벨셋(4 회 반복)과 웹셋을 합쳐 r4 에서 fine-tune 했다.

- 검증 mAP50 0.775 → 0.848.
- 까마귀 종 변별이 크게 좋아졌다.
- **회귀**: 화면을 다시 촬영한 영상에서 먼 나무·건물 덩어리를 `others` 로, 그것도
  높은 신뢰도로 잡았다. 그 클립들의 종 다수결이 `others` 로 넘어갔다.

검증 점수만 봤다면 배포했을 모델이다.

### 8.3 r6 — 원인 클래스를 빼고 배경을 넣었다

오탐이 전부 `others` 였다. 그래서 새로 들어간 웹셋의 `others` 를 원인으로 보고
그쪽을 덜어 냈다.

- 웹셋에서 `others` 박스가 든 이미지 약 3 천 장을 뺐다.
- 현장 연속 녹화에서 두 모델 모두 아무것도 잡지 않은 프레임을 **배경 음성 샘플**로
  넣었다.

결과: 검증 mAP50 0.818. r5 보다 낮다. 같은 녹화본에서 그 `others` 오탐은 0 건이 됐다.
r6 를 배포했다.

### 8.4 비교는 같은 입력으로

r4 · r5 · r6 를 **같은 연속 녹화 세그먼트**에 오프라인으로 돌려 비교했다. 기한부 연속
녹화 API 로 시험 영상을 재생하는 동안만 녹화하고, 그 파일에 엔진을 바꿔 가며 돌린다.
라이브로 세 번 재생해 비교하면 재생 타이밍과 조명이 매번 달라 모델 차이와 섞인다.

한계도 있다. 오프라인 수치는 H.264 로 한 번 압축된 영상 기준이라 라이브보다 낮게
나온다. 오프라인 비교는 **모델 간 순위**를 정하는 데 쓰고, 절대 수치는 교체 뒤
라이브에서 다시 본다.

### 8.5 아직 안 된 것

- 비둘기는 여전히 까마귀와 섞인다. r6 에서 좋아진 클립과 나빠진 클립이 같이 있다.
- 웹 근접 사진을 더 넣어도 멀리 있는 작은 새의 종 변별은 다 풀리지 않는다. 현장
  영상의 라벨이 필요하다.
- safe 서브카테고리 재라벨링 (§4 의 숙제 그대로).

### 8.6 박스 3 색

| 색 | 의미 |
|---|---|
| 빨강 | 유해조류 (종 확정) |
| 노랑 | 유해조류인데 종이 `others` |
| 초록 | 비유해조류 |

`others` 를 따로 칠한 것은 r5 의 회귀를 겪은 뒤다. 노란 박스가 배경에 서 있으면
그 자리에서 눈에 띈다. 대시보드와 평가 도구([`evaluation.md`](./evaluation.md))가
같은 색을 쓴다.

---

## 참고

- `apps/perception/src/bd_perception/pipeline.py` — SUB→tracker→policy→PUB 실체
- `apps/perception/src/bd_perception/tracker.py` — IoU greedy tracker
- `apps/perception/src/bd_perception/policy.py` — threat_score + primary 선택
- `apps/perception/src/bd_perception/mapping.py` — label_map 6 종 이력
- `apps/inference/src/bd_inference/backends/trt.py` — TRT wrapper (RTDETR/YOLO 자동 판별)
- `data/ontology/birds.v1.yaml` — UI 매핑 (perception 은 참조 안 함)
