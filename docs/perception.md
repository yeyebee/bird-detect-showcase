# Perception — 비전 인식 파이프라인

카메라 프레임에서 조류를 탐지하고, 프레임 사이에서 같은 개체를 트랙으로 묶고, 방제할
표적 하나를 고르는 경로의 설계 문서다. 추론 서버(`bd-inference`), 추론 클라이언트
(`bd-capture`), 추적·표적 선정(`bd-perception`) 세 프로세스를 다룬다.

## 1. 개요

| 항목 | 사양 |
|---|---|
| 역할 | 프레임 → 탐지 박스 → 트랙 → 표적 1 개 |
| 입력 | USB UVC 카메라, 1280×720 BGR uint8, 5 fps |
| 탐지 모델 | YOLOv11n, 7 클래스, 운영 가중치 r6 |
| 추론 런타임 | TensorRT FP32 엔진, 입력 1280×1280, batch 1 |
| 추론 지연 | p50 67 ms / p95 82 ms (전처리 + 실행 + 후처리) |
| 트래커 | IoU greedy 매칭 (IoU ≥ 0.3), 누락 10 프레임까지 트랙 유지 |
| 분류 안정화 | 트랙별 최근 10 프레임 다수결 (도메인 라벨, 종) |
| 표적 선정 | threat score 4 항 가중합, 최소 수명 3 프레임, switch margin 0.15 |
| 출력 | `DetectionEvent` (트랙마다), `TargetEvent` (프레임당 최대 1 개), `TrackLostEvent` |
| 좌표계 | 추론 이후의 모든 bbox 는 원본 프레임 픽셀 좌표 (x1, y1, x2, y2) |

## 2. 구성 요소

| 구성 요소 | 선택 | 설정 |
|---|---|---|
| 탐지 모델 | YOLOv11n (Ultralytics) | 학습 imgsz 640, 내보내기 imgsz 1280 |
| 교환 형식 | ONNX | opset 16, simplify, 입력 `images` / 출력 `output0`, 고정 shape |
| 추론 엔진 | TensorRT 10.x (JetPack 6, `trtexec`) | FP32, workspace 2048 MB, `--useCudaGraph` |
| GPU 바인딩 | cuda-python (`cudart`) | 입력·출력 device buffer 각 1 개, stream 1 개 |
| 영상 처리 | OpenCV | BGR→RGB 변환, `INTER_LINEAR` resize |
| 추론 호출 | gRPC `birddetect.inference.v1.Inference` | 포트 50051, bidi stream, worker thread 4 |
| 프레임 전달 | POSIX 공유 메모리 링 (`FrameRing`) | 이름 `bdcap_main`, 8 슬롯 × 2.76 MB (1280×720×3), 컨테이너 `ipc: host` |
| 이벤트 | ZeroMQ PUB/SUB + msgpack | 5556 `inference.raw`, 5557 `perception.*` |
| 런타임 설정 | SQLite WAL `runtime_state` 테이블 | key-value, 프레임마다 조회 |

이 문서의 파라미터 값은 Docker Compose 배포 인자와 코드 기본값이다.

## 3. 아키텍처

```mermaid
flowchart LR
  CAM["USB UVC 카메라<br/>1280×720 @ 5 fps"]
  subgraph CAP["bd-capture"]
    RING["FrameRing writer<br/>8 슬롯"]
    CLI["gRPC client<br/>DetectStream"]
  end
  SHM[("공유 메모리<br/>bdcap_main")]
  subgraph INF["bd-inference"]
    LOADER["FrameLoader"]
    BACKEND["InferenceBackend<br/>TRTBackend"]
  end
  subgraph PER["bd-perception"]
    MAP["label map<br/>conf filter"]
    TRK["Tracker"]
    POL["Policy"]
  end
  CTRL["bd-control"]
  SINK["bd-recorder / bd-api"]
  CAM --> RING --> SHM
  RING --> CLI
  CLI -- "FrameMsg (shm 참조)" --> LOADER
  SHM -. "attach + copy" .-> LOADER
  LOADER --> BACKEND
  BACKEND -- "DetectionMsg" --> CLI
  CLI -- "5556 inference.raw" --> MAP
  MAP --> TRK --> POL
  POL -- "5557 perception.target" --> CTRL
  TRK -- "5557 perception.detection / track_lost" --> SINK
```

| 프로세스 | 책임 | 갖지 않는 것 |
|---|---|---|
| `bd-capture` | 프레임 취득, 공유 메모리 링 소유(writer), gRPC 클라이언트, 추론 결과를 `inference.raw` 로 발행 | 모델, 추적 상태 |
| `bd-inference` | 프레임 로드, 전처리 · TensorRT 실행 · 후처리, 원본 좌표 박스 반환 | 프레임 간 상태 |
| `bd-perception` | 라벨 매핑, 신뢰도 필터, 트래커, 표적 선정, 이벤트 발행 | 프레임 픽셀 (박스 좌표만 쓴다) |

| 메시지 | 경로 | 주요 필드 |
|---|---|---|
| `FrameMsg` | capture → inference (gRPC) | seq, ts_ns, format, width, height, shm_name, shm_offset, shm_size |
| `DetectionMsg` | inference → capture (gRPC) | seq, ts_ns, latency_us, boxes[x1, y1, x2, y2, cls, conf], model_version, backend |
| `InferenceDetection` | capture → perception (`inference.raw`) | seq, ts_ns, frame_width, frame_height, latency_us, boxes |
| `DetectionEvent` | perception → recorder, api (`perception.detection`) | track_id, class_name, stable_class, species, confidence, bbox, area, lifetime_frames |
| `TargetEvent` | perception → control (`perception.target`) | track_id, class_name, threat_score, confidence, center_x, center_y, bbox, lifetime_frames, zoom_level |
| `TrackLostEvent` | perception → recorder (`perception.track_lost`) | track_id, last_seen_seq, last_class_name |

`seq` 는 capture 가 붙이는 단조 증가 번호이고 요청·응답·이벤트가 같은 값을 들고 간다.
letterbox 역변환은 inference 안에서 끝나므로 하류는 원본 좌표만 다룬다.

## 4. 추론

### 4.1 백엔드 추상화

서버는 `InferenceBackend` 프로토콜에만 의존한다. 백엔드는 `--backend` 인자로 고른다.

```python
# apps/inference/src/bd_inference/backends/base.py (발췌)
@runtime_checkable
class InferenceBackend(Protocol):
    def infer(self, frame: np.ndarray) -> list[Detection]: ...   # BGR uint8 HxWx3 → 박스
    def model_info(self) -> ModelInfo: ...                       # 이름 · 버전 · 입력 크기 · 라벨
# Detection(x1, y1, x2, y2, cls, conf) — frozen dataclass, 원본 프레임 픽셀 좌표
```

| 백엔드 | 구현 | 용도 |
|---|---|---|
| `trt` | TensorRT 엔진 + cuda-python | 운영 |
| `ultralytics` | `ultralytics.YOLO` (`.pt`, PyTorch CPU/CUDA) | 개발 PC 검증 |
| `dummy` | 고정 박스 또는 빈 결과 (`--empty-detections`) | IPC 경로 검증, 모델 없이 나머지 프로세스 기동 |

`tensorrt` 와 `ultralytics` 는 필요할 때만 import 한다. 해당 패키지가 없는 환경에서도
서버 모듈은 뜨고 `dummy` 로 동작한다.

### 4.2 gRPC 서비스와 공유 메모리 참조 모드

운영 경로는 bidi stream `DetectStream` 이다. 요청 1 건에 같은 `seq` 의 응답 1 건이 온다.
unary RPC 로 `DetectOnce`(단발 추론), `GetModelInfo`(이름 · 버전 · 입력 크기 · 라벨),
`Ping`(nonce 왕복) 이 있다.

`FrameMsg` 는 `payload` 인라인과 공유 메모리 참조 두 전송 모드를 갖는다. 운영은 참조
모드와 `RAW_BGR` 포맷을 쓴다. gRPC 로는 수십 바이트의 참조만 가고, 2.76 MB 프레임은
공유 메모리로 전달된다.

1. capture 가 `FrameRing.write(frame)` 으로 다음 슬롯에 쓴다. `offset = slot × slot_bytes`,
   슬롯 번호는 8 로 나눈 나머지로 돈다. 한 슬롯은 8 프레임(1.6 s) 뒤에 덮어쓴다.
2. capture 가 `FrameMsg(shm_name, shm_offset, shm_size, width, height)` 를 stream 에 넣는다.
3. inference 의 `FrameLoader` 가 호출마다 attach → `(H, W, 3)` view → `copy()` → `close()`
   한다. 호출마다 attach 하므로 capture 가 링을 다시 만들어도 이전 매핑을 읽지 않는다.
4. 응답 `DetectionMsg` 는 `latency_us`(프레임 로드 + 추론)를 싣고, capture 가 프레임
   크기를 붙여 `inference.raw` 로 발행한다.

클라이언트는 요청을 generator 로 공급하고 응답은 worker thread 가 소비한다. main thread 는
stop Event 를 0.5 s 주기로 polling 하므로, 응답이 오지 않는 상황에서도 SIGTERM 이 0.5 s
안에 처리되고 공유 메모리 unlink 까지 도달한다. capture 는 같은 이름의 잔존 세그먼트를
지우고 링을 만든다(`force=True`).

### 4.3 전처리와 TensorRT 실행

엔진의 입력 텐서 shape `(1, 3, in_h, in_w)` 가 캔버스 크기를 정한다. 입력 크기는 인자가
아니라 엔진 파일에서 읽는다.

```
r      = min(in_h / h0, in_w / w0)
new_w  = round(w0 · r),  new_h = round(h0 · r)
left   = (in_w − new_w) // 2,  top = (in_h − new_h) // 2
```

1. BGR → RGB.
2. `(new_w, new_h)` 로 `INTER_LINEAR` resize, 값 114 로 채운 캔버스의 중앙에 배치.
3. `float32`, `/255`, HWC → NCHW, batch 1.
4. `cudaMemcpyAsync` (H2D) → `execute_async_v3` → `cudaMemcpyAsync` (D2H) →
   `cudaStreamSynchronize`. 단일 stream 이다.

1280×720 프레임과 입력 1280 엔진에서는 `r = 1.0`, `left = 0`, `top = 280` 이다. 프레임은
축소 없이 들어가고 위아래 280 px 가 패딩이다. host buffer(numpy) 와 device buffer
(`cudaMalloc`) 는 초기화에서 한 번 할당해 매 프레임 재사용한다.

### 4.4 후처리

출력 shape 로 모델 계열을 판별한다. `(1, 4+nc, N)` 은 YOLO, `(1, N, 6)` 은 RT-DETR 이다.
같은 wrapper 가 두 계열의 엔진을 받는다. 운영 엔진의 출력은 `(1, 11, 33600)` 이다
(nc = 7, 예측 위치 수는 stride 8 / 16 / 32 에서 160² + 80² + 40²).

```
o      = output[0].T                      # (N, 4+nc) — cx, cy, w, h, 클래스 점수 nc 개
conf   = max(o[:, 4:], axis=1)            # 클래스 점수의 최댓값
cls    = argmax(o[:, 4:], axis=1)
keep   = conf >= conf_threshold
boxes  = cxcywh → xyxy                    # 캔버스 픽셀
idx    = greedy_nms(boxes, conf, iou_threshold)
x_orig = (x_canvas − left) / r,  y_orig = (y_canvas − top) / r
```

| 파라미터 | 값 | 인자 |
|---|---|---|
| conf threshold | 0.25 | `--conf-threshold` |
| NMS IoU threshold | 0.45 | `--iou-threshold` |
| NMS 방식 | class-agnostic greedy (신뢰도 내림차순) | — |
| 진단 로그 | 30 프레임마다 `max_score`, 0.5 / 0.25 / 0.10 초과 개수, bbox 최댓값, 유지 박스 수 | — |

신뢰도 필터는 두 단이다. inference 는 0.25 미만을 버리고, perception 은 런타임 설정
`perc.min_confidence` 미만을 트래커에 넣지 않는다. 두 값 사이의 약한 탐지는
`inference.raw` 에 실리지만 트랙이 되지 않는다. 평가 도구는 0.25 와 0.5 를 기준으로 박스를
가는 선과 굵은 선으로 나눠 그린다.

### 4.5 엔진 빌드

```
yolo export model=best.pt format=onnx imgsz=1280 opset=16 simplify=True
BD_TRT_PRECISION=fp32 build_trt_engine.sh <model>.onnx     # trtexec, Jetson 에서 실행
```

- 엔진은 실행 장치에서 만든다. 엔진은 GPU 아키텍처와 TensorRT 버전에 묶인다.
- 클래스가 5 개 이상인 모델은 FP32 엔진으로 만든다. 신뢰도 채널의 정밀도를 보존한다.
- 학습은 imgsz 640, 내보내기는 imgsz 1280 이다. 입력 640 에서는 `r = 0.5` 라 프레임의
  28×30 px 객체가 약 14×15 px 로 들어간다. 입력 1280 은 원본 화소를 그대로 준다.
- 클래스 구성이 같은 회차 사이의 가중치 교체는 엔진 파일 경로 하나를 바꾸는 일이다.
  회차별 구성은 [`datasets.md`](./datasets.md) 에 있다.

## 5. 라벨 매핑

perception 입구에서 모델의 클래스 인덱스를 두 가지로 푼다. 도메인 라벨은 표적 선정에,
종은 표시와 기록에 쓴다. 운영 매핑은 `--label-map species7` 이다.

| cls | 종 (species) | 도메인 라벨 |
|---|---|---|
| 0 ~ 5 | crow, magpie, pigeon, sparrow, bulbul, others | `harmful_bird` |
| 6 | safe_bird | `safe_bird` |

- 매핑에 없는 인덱스는 버린다. 트랙도 이벤트도 만들지 않는다.
- 매핑은 코드에 정의하고 인자로 고른다 (`species7`, `species6`, `species5`, `binary2`,
  `binary1`, `legacy3`). 엔진 경로와 이 인자 두 개로 이전 가중치로 되돌아간다.
- 온톨로지 yaml 은 대시보드가 편집하는 표시 메타데이터다. 운영 구성의 perception 은 그
  파일을 읽지 않으므로 편집 중의 파싱 오류가 추적에 닿지 않는다.

## 6. 트래커

단일 카메라용 IoU greedy 트래커다. Kalman 예측과 Hungarian 배정을 두지 않는다. 화면에
소수의 객체가 보이는 조건에서 IoU 매칭으로 충분하고, 구현이 200 줄 남짓이다.

### 6.1 트랙 자료구조

| 필드 | 의미 |
|---|---|
| `id` | 1 부터 단조 증가. 재사용하지 않는다 |
| `bbox`, `confidence`, `class_name` | 마지막으로 매칭된 탐지의 값 |
| `first_seen_seq`, `last_seen_seq` | 생성 프레임, 마지막 매칭 프레임 |
| `lifetime_frames` | 매칭된 프레임 수 (생성 시 1) |
| `missing_frames` | 연속 누락 프레임 수 (매칭되면 0) |
| `class_history`, `species_history` | `deque(maxlen=10)` |
| `stable_class`, `species` | 각 history 의 다수결 |

### 6.2 update 한 단계

```python
def update(detections, seq):                      # 의사코드
    pairs = [(iou(t.bbox, d.bbox), ti, di)
             for ti, t in enumerate(tracks) for di, d in enumerate(detections)
             if iou(t.bbox, d.bbox) >= iou_threshold]
    pairs.sort(reverse=True)                      # IoU 큰 순
    for _, ti, di in pairs:                       # greedy 1:1 배정
        if trk_used[ti] or det_used[di]:
            continue
        trk_used[ti] = det_used[di] = True
        match(tracks[ti], detections[di], seq)    # bbox · conf 갱신, lifetime += 1, missing = 0,
                                                  # history append → stable_class, species 재계산
    for d in unmatched(detections):
        spawn(d, seq)                             # id = next_id; lifetime = 1; stable_class = d.class_name
    for t in unmatched(tracks):
        t.missing_frames += 1
    last_destroyed = [t for t in tracks if t.missing_frames >  max_missing_frames]
    tracks         = [t for t in tracks if t.missing_frames <= max_missing_frames]
```

| 파라미터 | 값 | 인자 | 의미 |
|---|---|---|---|
| `iou_threshold` | 0.3 | `--iou-threshold` | 매칭 후보의 IoU 하한 |
| `max_missing_frames` | 10 | `--max-missing` | 누락 10 프레임(2.0 s)까지 유지, 11 번째에 폐기 |
| `class_history_len` | 10 | 코드 상수 | 다수결 창 (5 fps 에서 2.0 s) |

### 6.3 수명 주기

상태는 enum 이 아니라 `lifetime_frames` 와 `missing_frames` 두 카운터로 정해진다. 아래
표의 3 과 10 은 `min_lifetime_frames` 와 `max_missing_frames` 의 운영 값이다.

```mermaid
stateDiagram-v2
  [*] --> Tentative: 매칭 안 된 탐지
  Tentative --> Confirmed: lifetime_frames 가 min_lifetime 도달
  Tentative --> Missing: 매칭 실패
  Confirmed --> Missing: 매칭 실패
  Missing --> Tentative: 재매칭, lifetime 미달
  Missing --> Confirmed: 재매칭, lifetime 충족
  Missing --> [*]: missing_frames 가 max_missing 초과
```

| 상태 | 조건 | 발행 | 표적 후보 |
|---|---|---|---|
| Tentative | `lifetime_frames < 3`, 이번 프레임 매칭 | `DetectionEvent` | 아님 |
| Confirmed | `lifetime_frames ≥ 3`, 이번 프레임 매칭 | `DetectionEvent` | 가능 |
| Missing | `1 ≤ missing_frames ≤ 10` | 없음 | lifetime 이 3 이상이면 가능 |
| 폐기 | `missing_frames > 10` | `TrackLostEvent` | — |

- Missing 트랙은 마지막 bbox 와 lifetime 을 유지한다. 탐지가 10 프레임(2.0 s)까지 끊겨도
  같은 `id` 로 이어지고, 표적이었다면 그동안 `TargetEvent` 가 마지막 위치로 나간다.
- `DetectionEvent` 는 이번 프레임에 매칭된 트랙에만 나간다 (`last_seen_seq == seq`).
- `TrackLostEvent` 는 폐기되는 모든 트랙에 나간다. recorder 가 이 이벤트로 해당 트랙을
  향했던 방제 명령의 결과(`chase_outcome`)를 표시한다.

### 6.4 stable class 와 종 다수결

`stable_class` 와 `species` 는 최근 10 프레임 history 의 최빈값이다. 동률이면 창 안에서
먼저 나온 값이 이긴다. 도메인 라벨과 종을 같은 창으로 안정화하므로, history 가 쌓인
트랙에서 한 프레임의 오분류는 표적 판정과 화면 표시 어느 쪽도 바꾸지 않는다.
`DetectionEvent` 는 프레임별 값(`class_name`)과 안정화한 값(`stable_class`, `species`)을
함께 싣고, 표적 선정은 안정화한 값만 본다.

## 7. 표적 선정

### 7.1 threat score

```
proximity   = clamp(1 − dist(center, frame_center) / dist(corner, frame_center), 0, 1)
size        = min(area / (W · H · 0.5), 1)
persistence = min(lifetime_frames / 30, 1)
conf        = clamp(confidence, 0, 1)
threat      = 0.3 · proximity + 0.2 · size + 0.2 · persistence + 0.3 · conf
```

| 항 | 가중치 | 1.0 이 되는 조건 |
|---|---|---|
| proximity | 0.3 | bbox 중심이 화면 중심 (모서리에서 0.0) |
| size | 0.2 | bbox 면적이 프레임 면적의 50% |
| persistence | 0.2 | 매칭 30 프레임 (5 fps 에서 6 s) |
| confidence | 0.3 | 모델 신뢰도 1.0 |

가중치의 합이 1.0 이므로 점수는 0.0 ~ 1.0 이다.

### 7.2 후보 조건과 hysteresis

후보는 세 조건을 모두 만족하는 트랙이다: `stable_class == harmful_bird`,
`lifetime_frames ≥ min_lifetime_frames`(3), `threat ≥ min_threat_score`(0.2).

```python
# apps/perception/src/bd_perception/policy.py (발췌)
candidates.sort(key=lambda kv: kv[0], reverse=True)
top_score, top_track = candidates[0]
# 기존 target 이 여전히 유효 — challenger 가 margin 초과 시에만 스위치
if (
    incumbent is not None
    and top_track.id != incumbent[1].id
    and top_score <= incumbent[0] + c.switch_margin
):
    return incumbent[1]
return top_track
```

- 직전 표적(incumbent)이 후보에 남아 있으면 도전자는
  `score > incumbent.score + switch_margin`(0.15) 일 때만 표적을 넘겨받는다. 신뢰도의
  순간 변동으로 표적이 오가지 않고, PTZ 가 두 개체 사이에서 흔들리지 않는다.
- incumbent 가 후보에서 빠지면(폐기 또는 조건 미달) 그 프레임에 최고점 후보가 승계한다.
- 최소 수명 3 프레임은 한두 프레임짜리 탐지를 표적에서 제외한다. 5 fps 에서 첫 탐지
  프레임부터 표적 확정까지 400 ms 가 된다.

### 7.3 TargetEvent 는 프레임당 최대 1 개

액추에이터가 한 벌(PTZ 1, 레이저 1)이므로 선택은 perception 이 하고 control 은 받은
표적 하나를 실행한다. 후보가 없으면 발행하지 않는다. control 은 `TargetEvent` 가 1.0 s
동안 없으면 safe state 로 전환한다 ([`control.md`](./control.md)).

### 7.4 줌 연동 픽셀 임계값

`TargetEvent.zoom_level` 은 control 의 조준 deadzone 을 정한다. 임계값은 zoom ≤ 2× 에서
15 px, ≤ 5× 에서 10 px, 그보다 크면 5 px 다. 줌이 클수록 같은 픽셀 오차가 더 큰 각도
오차이므로 임계값을 줄인다. control 은 EMA 로 평활한 조준 오차의 크기가
`임계값 × deadzone_multiplier` 보다 작으면 pan/tilt 속도를 0 으로 둔다. `zoom_level` 은
perception 의 `--zoom` 인자 값이며 기본값은 1.0 이다.

## 8. 런타임 튜닝 (KV)

대시보드 슬라이더가 `runtime_state` 테이블에 값을 쓰고, perception 이 프레임마다 읽는다.

| key | 범위 | step | 기본값 | 적용 지점 |
|---|---|---|---|---|
| `perc.min_confidence` | 0.0 ~ 0.95 | 0.05 | 0.0 | 트래커 진입 전 신뢰도 필터 |
| `perc.min_threat` | 0.0 ~ 0.9 | 0.05 | 0.2 | 표적 후보의 최소 threat score |
| `perc.min_lifetime` | 1 ~ 30 | 1 | 3 | 표적 후보의 최소 `lifetime_frames` |
| `perc.switch_margin` | 0.0 ~ 0.5 | 0.01 | 0.15 | 표적 전환 hysteresis |

- 프레임 처리의 첫 단계에서 네 key 를 조회한다. 값이 달라졌을 때만
  `dataclasses.replace` 로 새 `PolicyConfig` 를 만들어 교체한다. `PolicyConfig` 는 frozen
  dataclass 다.
- key 가 없으면 현재 값(기동 인자)을 유지한다. DB 를 열지 못하거나 읽지 못해도 프로세스는
  직전 값으로 계속 돈다.
- 값은 DB 파일에 있으므로 재시작 뒤에도 유지되고, 변경은 다음 프레임부터 반영된다.
- 트래커의 `iou_threshold` 와 `max_missing_frames` 는 기동 인자다.

## 9. 성능 · 확인된 동작

**추론 지연.** 같은 연속 녹화 세그먼트를 Jetson 에서 엔진만 바꿔 오프라인으로 돌린
값이다. `TRTBackend.infer` 한 번(전처리 + 실행 + 후처리)을 재고 처음 5 프레임은 뺀다.

| 엔진 입력 | p50 | p95 | 1280×720 의 28×30 px 안팎 까치 |
|---|---|---|---|
| 640 | 22 ms | 35 ms | 신뢰도 하한을 내려도 탐지 없음 |
| 1280 | 67 ms | 82 ms | 신뢰도 0.52 ~ 0.66 |

5 fps 의 프레임 간격은 200 ms 다. 입력 1280 의 p95 82 ms 는 그 안에 든다.

![같은 프레임의 640 입력과 1280 입력](./img/input-640-vs-1280.jpg)

*같은 녹화 프레임, 같은 가중치. 입력 1280 엔진은 이 까치를 신뢰도 0.66 으로 잡는다.*

**통합 시험 (r6, 입력 1280, 5 fps).** 측정 조건과 차시별 표는 [`results.md`](./results.md).

| 지표 | 값 |
|---|---|
| 영상 탐지 정밀도 | 93.8% (정탐 1,031 / 오탐 68, 종까지 맞아야 정탐) |
| 까치 4 차시 | 박스 421 건 전부 까치 |
| 비유해조류 2 차시 | 박스 334 건 중 유해조류 판정 0 건, 레이저 명령 0 건 |
| 첫 탐지 → 제어보드 응답 | 평균 426 ms, 유해조류 8 차시 전부 2 초 이내 |

8 차시 중 7 차시의 반응 시간이 388 ~ 420 ms 다. 첫 탐지 프레임에서 최소 수명 3 프레임을
채우기까지의 2 프레임 간격(400 ms)에 명령 왕복 약 2 ms 가 더해진 값으로, 7.2 절의 설계와
일치한다.

**단위 테스트가 고정하는 동작** (`apps/perception/tests/`).

- 한 트랙에 탐지 둘이 겹치면 IoU 가 큰 쪽이 매칭되고 나머지는 새 트랙이 된다.
- `max_missing_frames` 를 넘긴 트랙은 그 update 의 `last_destroyed` 에만 나타난다.
- 4 프레임 동안 pigeon 이던 트랙에 safe_bird 1 프레임이 들어와도 도메인과 종이 유지된다.
- `safe_bird` 트랙은 `DetectionEvent` 는 나가고 `TargetEvent` 는 나가지 않는다.
- 도전자가 margin 을 넘지 못하면 incumbent 가 유지되고, incumbent 가 사라지면 즉시 승계한다.

## 10. 관련 문서

- [`architecture.md`](./architecture.md), [`messages.md`](./messages.md) — 프로세스 구조, 이벤트 스키마, 공유 메모리 링
- [`models.md`](./models.md), [`datasets.md`](./datasets.md) — 모델 사양, 클래스 체계와 학습 회차 r1 → r6
- [`control.md`](./control.md) — `TargetEvent` 이후의 PTZ · 레이저 제어
- [`recorder.md`](./recorder.md) — 연속 녹화 (오프라인 엔진 비교의 입력)
- [`evaluation.md`](./evaluation.md), [`results.md`](./results.md) — 평가 방법과 측정값
- [`hardware.md`](./hardware.md) — 카메라와 컴퓨터
