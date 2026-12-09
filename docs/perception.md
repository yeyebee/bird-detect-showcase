# Perception

Vision 인식 파이프라인의 설계 근거와, 실제로 겪은 회귀·롤백의 경과를 적는다.
튜토리얼이 아니라 결정 기록 (decision log) 이다.

읽는 순서:
1. 흐름 요약 (capture → inference → perception → control)
2. YOLOv11n + TensorRT 선택과 **FP32 강제** 배경
3. label_map 진화 (5 → 7 → 6 → 7 → 실제로 뭐가 됐나)
4. safe_bird 오탐 회귀 서사 — 데이터 문제를 코드로 회피하다가 나온 임시 방편들
5. Tracker + Policy + runtime tuning
6. **v1.1 (2026-11)**: 입력 1280 전환과 r5 → r6 — [§8](#8-v11--입력-1280-r5--r6-2026-1011)

---

## 1. 흐름

```mermaid
flowchart TD
  CAM["V4L2 (USB webcam)"]
  CAP["bd-capture"]
  INF["bd-inference<br/>TRTBackend (YOLOv11n .engine)"]
  REC["bd-recorder<br/>(ring buffer attach)"]
  RAW["inference.raw (ZMQ 5556)"]
  subgraph PERC["bd-perception"]
    P1["map_cls(cls_id) → domain label<br/>(harmful_bird / safe_bird / drop)"]
    P2["conf filter (runtime KV)"]
    P3["IoU greedy tracker<br/>(track_id 부여, class_history 다수결)"]
    P4["policy.pick_primary(tracks)<br/>threat_score + hysteresis"]
    P5["DetectionEvent (모든 트랙) +<br/>TargetEvent (primary 1개) PUB"]
    P1 --> P2 --> P3 --> P4 --> P5
  end
  DET["perception.detection (5557)"]
  TGT["perception.target (5557)"]
  LOST["perception.track_lost (5557)"]
  CAM -->|"640×480 BGR uint8"| CAP
  CAP -->|"gRPC bidi (frame ref)"| INF
  CAP -->|"SHM 슬롯 write + FrameReadyEvent PUB"| REC
  INF -->|"boxes: [cx,cy,w,h,conf,cls] per anchor<br/>→ letterbox 역변환 → NMS → InferenceBox 리스트"| RAW
  RAW --> P1
  P5 --> DET
  P5 --> TGT
  P5 --> LOST
  DET --> RECDB["recorder (DB)"]
  DET --> API["api (UI/WS)"]
  TGT --> CTRL["control<br/>(PTZ 자동 추적)"]
  LOST --> RECOUT["recorder<br/>(chase_outcome 마킹)"]
```

BBox 좌표는 **원본 프레임 픽셀 좌표**다. letterbox 에서 캔버스 픽셀로, 캔버스 픽셀에서
원본 픽셀로 가는 역변환은 inference 단계에서 끝낸다. 그래서 perception 은 원본 좌표만
다룬다.

---

## 2. YOLOv11n · TensorRT · FP32

### 왜 YOLOv11n

Legacy 는 RTDETR-l 을 썼다. 이 모델은 Jetson Orin Nano 15 W 모드에서 30 fps 를 내지
못한다. 40+ ms/frame 이 걸리고, 게다가 FP16 export 는 수치 (numeric) 가 이상하다. 후보는
다음과 같았다.

- **RTDETR** — small SOTA 이지만 export 안정성이 낮다.
- **YOLOv8n** — 안정적이다. 당시에는 작은 객체에 anchor 튜닝 부담이 있다고 보았다.
  v8 도 anchor-free 라서 이 판단은 틀린 것이었다.
- **YOLOv11n** — 채택했다. Anchor-free head 이고, `ultralytics` 가 공식 지원하며, ONNX
  export 가 검증됐다.

YOLOv11n TRT FP32 는 15 fps 로 안정적이다. FP16 은 아래 이유로 포기했다.

### FP32 강제 (5+ class)

**증상**: YOLOv11n 5-class (crow/magpie/pigeon/sparrow/others) 를 FP16 으로 export 하면,
실제로는 새가 없는데도 inference 통계에서 `max_score > 0.99` 가 anchor 다수에 걸린다.
NMS 를 거친 뒤에도 저품질 박스가 대량으로 남는다.

**원인**: 5 개 class score 를 모두 sigmoid 에 통과시키면, logits 이 조금만 커도 FP16
mantissa 가 1.0 에 포화한다 (saturate). 2-class 는 여유가 있는데 5+ class 에서는 배경
anchor 도 1.0 으로 붙어 버린다.

**조치**: `trtexec` 에서 `--fp16` 을 뺐다. 지연은 30 ms 에서 60 ms 로 늘지만 유의미한
오탐이 사라진다. `apps/inference/src/bd_inference/backends/trt.py` 는 FP16/FP32 를 자동
감지하고, 5+ class 엔진을 배포할 때는 FP32 만 쓴다.

### TRT wrapper 특징 (`backends/trt.py`)

- **출력 종류 자동 판별.** `(1, queries, 6)` 은 RTDETR, `(1, 4+nc, anchors)` 는 YOLO 로
  본다. 같은 wrapper 로 두 계열이 모두 동작한다.
- **letterbox 파라미터 재사용.** preprocess 에서 만든 `(r, top, left)` 를 postprocess 로
  넘겨 캔버스 좌표를 원본 좌표로 역변환한다.
- **디버그 샘플링.** 30 프레임마다 raw score 분포를 로그로 남긴다 (`max_score`,
  `cnt_gt_50`, `cnt_gt_25`, `cnt_gt_10`, `bbox_max`). "사진 · 저신뢰 장면" 을 진단하는 데
  꼭 필요하다. 사용자가 "왜 안 잡혀요" 라고 물을 때 raw 값을 바로 볼 수 있다.
- **GPU 메모리 재사용.** host buffer 와 device buffer 를 init 에서 한 번 할당하고 매
  프레임 다시 쓴다.

### Dummy 백엔드

`--backend dummy --empty-detections` 로 시작하면 빈 결과만 발행한다. 이유는 다음과 같다.

- 카메라가 없는 노드에서 나머지 파이프라인만 스모크 테스트한다.
- 모델 파일이 없을 때 (compose 첫 부팅 직후) 컨테이너가 crash 하지 않게 한다.
- `BD_INFERENCE_EXTRA_ARGS` env 를 채우기 전까지는 이 상태가 default 다.

---

## 3. label_map 진화

`apps/perception/src/bd_perception/mapping.py` 에는 6 종류의 매핑이 살아 있다. 이력을
지우지 않는 이유는 롤백 편의다. compose 의 `--label-map` 인자 하나로 즉시 이전 모델로
돌아갈 수 있어야 한다.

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

`species7` 매핑 (SPECIES_7_LABEL_MAP) 은 다음과 같다.

```
0: harmful_bird (crow)     4: harmful_bird (bulbul)
1: harmful_bird (magpie)   5: harmful_bird (others)
2: harmful_bird (pigeon)   6: safe_bird
3: harmful_bird (sparrow)
```

`species_map` (SpeciesMap) 은 별도다. UI 의 종별 표시와 종별 천적음 매핑에만 쓴다.
도메인 라벨 (harmful/safe) 은 방제 정책이고 종 이름은 표시 정책이다. 둘을 분리해야
한쪽의 정책 변경이 다른 쪽으로 새어 들지 않는다.

### `--label-map` 선택 방식

compose 의 `command:` 에 `--label-map species7` 을 준다. 다른 옵션 (`species6`,
`species5`, `legacy3`, `binary2`, `binary1`) 도 그대로 남아 있다. TRT 엔진을 교체한 뒤
컨테이너만 재시작하면 이전 모델로 롤백할 수 있다.

### ontology.yaml vs label_map 분리

`data/ontology/birds.v1.yaml` 은 UI 표시 (`kr`, `color`, `predator_sound`) 와 audio
매핑의 소스다. **perception 은 이 yaml 을 읽지 않는다.** `--label-map` 인자로 코드에
정의한 매핑을 쓴다. 이유는 두 가지다.

- yaml 은 6-class 를 지향하는 상태이고 실제 배포 엔진은 7-class 다. yaml 로 넘기면
  cls 6 을 label_map miss 로 건너뛰는 회귀 위험이 있다.
- yaml 은 UI 에서 실시간으로 편집된다 (predator_sound 매핑 편집). yaml 파싱이 실패했을
  때 트래킹이 통째로 죽으면 곤란하다.

교훈: 서비스 계층마다 자기가 감당할 수 있는 source of truth 만 참조해야 한다.

---

## 4. safe_bird 오탐 회귀 서사

이 절은 데이터 문제를 코드로 회피하려다 실패한 기록이다.

### 시작: r2 (7-class, safe_bird 도입)

협력 라벨링 팀이 Label Studio 에서 "이 새는 잡지 마세요" (백로 · 제비 등) 에 해당하는
새를 `safe_bird` 로 라벨링했다. 학습 데이터에 domain=safe_bird 양성 사례가 처음으로
들어갔다.

r2 를 배포한 직후 모델은 까마귀 정지 사진을 66–92% 신뢰도로 `safe_bird` 로 오분류했다.
현장 탐지에서도 마찬가지였다. crow track 의 다수결이 safe_bird 로 뒤집혔다.

나중에 검증한 원인은 다음과 같다.

- 학습 데이터의 safe_bird 사례 수가 harmful 에 비해 적고 배경 다양성이 부족했다.
- 몇몇 사진의 crow 는 라벨러의 판단으로 "회색 계열이면 safe" 로 마킹되어 있었다.
  라벨링 가이드가 부족했다.

### 시도 1: threshold 상향

Perception 의 `min_confidence` 를 슬라이더로 0.5 에서 0.7 로 올렸다. safe_bird 오탐이
그 임계값을 넘어 버려서 효과가 없었다.
**모델이 자기 오탐에도 신뢰도 90+% 를 붙이면 임계값으로는 막지 못한다.**

### 시도 2: --exclude-labels 로 safe_bird 박스 drop (r3)

학습 스크립트에 `--exclude-labels safe_bird` 를 줬다. safe_bird 박스만 학습 label 에서
빼고 이미지는 유지한다. 이렇게 하면 해당 영역이 자동으로 background 로 학습된다
(hard negative).

결과는 6-class 모델이고, safe_bird 오탐은 사라졌다. 대신 감지 성능이 전반적으로
떨어졌다. bulbul, others 같은 소수 클래스의 재현율 (recall) 이 눈에 띄게 낮아졌다.
safe_bird 를 지운 이미지들이 정보가 많은 샘플이었다는 뜻이다.

### 시도 3: ontology rename hack

r3 는 감지 성능이 낮아 r2 로 롤백했다. 그런데 배포 상태에서는 safe_bird 라벨이 여전히
crow 를 흡수하는 문제가 남았다.

임시 방편으로 `birds.v1.yaml` 에서 `safe_bird.kr: "보호종"` 을 `"까마귀"` 로 바꿨다.
UI 표시상으로만 crow 로 라벨링한 것이다 (사용자는 여전히 crow 로 인지 → 방제 진행).
도메인 매핑은 그대로 safe_bird 이라 방제가 되지 않는 문제는 여전했다. 실제로는 UI
색상만 crow 톤으로 바꾸는 정도의 임시 조치였다.

며칠 뒤 `safe_bird.kr: "까마귀" → "보호종"` 으로 원복했다. 이 임시 방편은 근본적인
해결이 아니라 심사 직전 상태의 임시 봉합이었다.

### 최종 상태 (r4)

`species7` 매핑으로 되돌아갔다. r2 와 비교하면 200 epoch 재학습으로 미미하게 개선됐다.
safe_bird 오탐은 여전히 문제로 남았다. 진짜 해결책은 데이터 정비다.

- Safe 서브카테고리 (백로 / 제비 / 박새 등) 를 별도 라벨로 재라벨링
- 라벨링 가이드 재작성 (회색 계열 crow 는 여전히 crow)
- 새 데이터셋 정비 후 재학습

즉 **모델이 못하는 것을 파이프라인 튜닝으로 회피하려는 시도는 결국 실패한다.** 데이터로
돌아가야 한다.

v1.1: safe 서브카테고리 재라벨링은 아직 하지 못했다. safe_bird 의 한글 표시는
"보호종" 에서 **"비유해조류"** 로 바꿨다.

### 왜 이 서사를 다 남겨두는가

`mapping.py` 의 6 개 매핑, `ontology.py` 의 v1/v2/v3 이력 주석, compose 의 `species7`
주석은 모두 이 경과의 산물이다. 이런 이력을 지우면 나중에 "왜 safe_bird 를 안 지웠지?"
같은 질문이 반복된다.

---

## 5. Tracker + Policy

### Tracker (`apps/perception/src/bd_perception/tracker.py`)

Legacy 는 `TargetManager` (Kalman + Hungarian + 5-component score) 를 썼다. Vision 노드에
얹기에는 코드가 무겁고 (~1000 LoC), 우리 경우 (소수의 큰 객체, 5–15 fps) 에는 과하다.

지금은 다음과 같이 한다.

- **IoU greedy 매칭.** 매 프레임 (track, detection) 쌍을 IoU 가 큰 순서로 greedy 하게
  배정한다.
- **매칭된 track**: bbox/conf 를 갱신하고 `lifetime_frames++`, `missing_frames=0` 으로
  두며 `class_history`/`species_history` 에 누적한다.
- **매칭되지 않은 detection**: 새 track 을 만든다 (단조 증가 id).
- **매칭되지 않은 track**: `missing_frames++`. `max_missing_frames=10` 을 넘으면 폐기한다.
- **`stable_class`**: `class_history` (maxlen 10) 의 다수결이다. 매 프레임의 최신 값 대신
  안정화한 값을 쓴다.
- **`species`**: 도메인 라벨과 대칭으로 `species_history` 의 다수결을 쓴다. 매 프레임
  뒤집히는 것을 막기 위해서다. 이 대칭이 없으면 "비둘기 태그 + 파란 crow 박스" 같은 UI
  불일치가 생긴다.

`Tracker.last_destroyed` 는 폐기 직전 상태를 유지한 채 리스트로 잡아 둔다. pipeline 이
여기서 `TrackLostEvent` 를 발행하고, recorder 가 최근 command 의 `chase_outcome` 을
마킹한다.

### Policy (`policy.py`)

`threat_score = w_proximity·proximity + w_size·size + w_persistence·persistence + w_confidence·conf`

기본 가중치는 각각 0.3 / 0.2 / 0.2 / 0.3 이다. Legacy 의 5 컴포넌트를 4 개로 줄였다.
`stability` 는 tracker 의 `stable_class` 로 흡수했다.

Primary target 선정 조건은 다음과 같다.

- `stable_class == harmful_bird`
- `lifetime_frames >= min_lifetime_frames` (기본 3, false-positive flash 차단)
- `threat_score >= min_threat_score` (기본 0.2, 원거리 저conf 차단)

**히스테리시스** (`switch_margin=0.15`): 기존 target 이 여전히 유효하면 challenger 는
`challenger.score > incumbent.score + margin` 을 만족해야 target 을 넘겨받는다. 매 프레임
최고점만 고르면 순간적인 conf 스파이크에 target 이 오락가락하고 PTZ 가 흔들린다.
히스테리시스가 이를 안정시킨다.

### `adaptive_pixel_threshold`

PTZ 추적 정밀도의 임계값이다 (픽셀). 줌이 클수록 임계값을 줄인다. Legacy 에서 가져온
현장 검증값은 다음과 같다.

- zoom ≤ 2× → 15 px
- zoom ≤ 5× → 10 px
- zoom > 5× → 5 px

---

## 6. Runtime tuning KV

`bd-api` 의 슬라이더가 SQLite `runtime_state` 에 값을 쓰고, `bd-perception` 이 매 프레임
`_refresh_tuning()` 으로 읽는다. WAL SELECT 는 마이크로초 단위라 5–30 Hz 에서는 부담을
무시할 수 있다.

지원하는 key 는 다음과 같다.

- `perc.min_confidence` — tracker 진입 전 detection conf 필터
- `perc.min_threat` — primary target 최소 threat_score
- `perc.min_lifetime` — primary target 최소 lifetime frames
- `perc.switch_margin` — target 스위치 히스테리시스

값이 바뀌면 `PolicyConfig` 를 `dataclasses.replace` 로 만든 새 인스턴스로 교체한다. Frozen
dataclass 라 race 가 없다. 다른 스레드가 예전 참조를 유지해도 안전하다.

이 패턴의 장점은 다음과 같다.

- 재시작 없이 현장에서 즉시 튜닝할 수 있다.
- 재시작한 뒤에도 값이 유지된다 (DB 파일이라서).
- 여러 서비스가 같은 패턴을 공유한다 (audio playback cooldown, PTZ auto mode,
  clips enabled).

---

## 7. `TargetEvent` 는 왜 최대 1 개

Control 은 물리 액추에이터 하나 (레이저 + 단일 PTZ) 만 조작한다. target 을 여러 개
발행하면 어느 쪽을 겨눌지 고르는 로직이 control 로 넘어간다.
**선택은 vision 이 하고 control 은 실행만 한다.** 관심사 분리다.

새가 두 마리 있으면 primary 는 threat_score 가 높은 쪽이다. 보통 크고, 가깝고, 오래 본
쪽이다. 놓친 track 은 target 이 소멸하면 즉시 challenger 로 승계한다.

`TrackLostEvent` 는 target 뿐 아니라 **소멸한 모든 track** 에 대해 발행한다. Recorder 가
이 값으로 최근 명령의 결과 (`chase_outcome`) 를 소급해 마킹한다. 이렇게 해서 KOLAS
"탐지 → 방제 → 이탈" 시계열 증거가 쌓인다.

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
