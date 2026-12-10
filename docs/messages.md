# Messages — 프로세스 간 인터페이스 명세

> 프로세스가 주고받는 것의 계약을 적는다. ZeroMQ 이벤트의 토픽과 필드, 직렬화와 시계 규약,
> gRPC 서비스, 공유 메모리 링, 브라우저로 가는 WebSocket 봉투다. 누가 누구에게 왜 붙는지는
> [`architecture.md`](./architecture.md) 4 절, 제어보드 시리얼 프레임은
> [`../firmware/esp32s3-ctrl.md`](../firmware/esp32s3-ctrl.md) 에 있다.

---

## 1. 개요

| 항목 | 값 |
|---|---|
| 범위 | ZeroMQ 이벤트 11 종, gRPC 서비스 1 개 (RPC 4 개), 공유 메모리 링 1 개, WebSocket 봉투 1 종 |
| 이벤트 전송 | ZeroMQ PUB/SUB over TCP. multipart 2 프레임: 토픽, 본문 |
| 본문 직렬화 | Pydantic v2 모델 → `model_dump(mode="python")` → msgpack |
| 검증 | 모든 모델이 `extra="forbid"`, `frozen=True`. 수신할 때마다 `model_validate` |
| 프레임 전달 | 공유 메모리 고정 슬롯 링. 메시지에는 `(이름, offset, size)` 참조만 싣는다 |
| RPC | proto3 `birddetect.inference.v1.Inference`, 양방향 스트림 |
| 시각 | `ts_ns` 나노초 정수. 프레임 계열 이벤트는 단조 시계, DB 와 명령 기록은 벽시계 (3.2 절) |
| 결합 키 | 프레임 번호 `seq`. 프레임·추론·탐지·표적 이벤트가 같은 값을 가진다 |
| 좌표 | 원본 프레임의 픽셀, float |

---

## 2. 구성 요소

| 패키지 | 파일 | 정의하는 것 | 라이브러리 |
|---|---|---|---|
| `bd_messages` | `events.py` | 이벤트 11 종, `BBox`, `InferenceBox`, `CommandType` | Pydantic (≥ 2.0) |
| `bd_messages` | `topics.py` | `Topic` enum 11 값 | — |
| `bd_messages` | `codec.py` | `encode`, `decode`, 토픽 → 클래스 등록표 | msgpack (≥ 1.0), pyzmq (≥ 25) |
| `bd_proto` | `inference.proto` | `Inference` 서비스, `FrameMsg`, `DetectionMsg` | grpcio (≥ 1.62), protobuf (≥ 4.25) |
| `bd_shmframe` | `ring.py` | `FrameRing`, `FrameMeta` | `multiprocessing.shared_memory`, numpy |
| `bd_api` | `ws_bridge.py`, `routes/stream.py` | WebSocket 봉투, MJPEG 파트 헤더 | FastAPI |

---

## 3. 공통 규칙

### 3.1 전송과 직렬화

| 규칙 | 내용 |
|---|---|
| 전송 단위 | multipart 2 프레임. 첫 프레임은 토픽 문자열(UTF-8), 둘째는 msgpack 본문 (`use_bin_type=True`) |
| 토픽 → 타입 | 이벤트 클래스가 자기 토픽을 클래스 변수로 가진다. 수신 측은 등록표로 토픽에서 클래스를 찾는다 |
| 검증 실패 | 모르는 필드, 범위 밖 값, 목록에 없는 Literal 은 `ValidationError`. 등록되지 않은 토픽은 `KeyError`. recorder 와 api 는 그 메시지를 기록하고 건너뛴다 |
| 구독 | 토픽은 점으로 나눈 계층이고 SUB 는 접두사로 매칭한다. 구독자는 필요한 토픽만 `SUBSCRIBE` 한다 |
| 전달 보장 | at-most-once. HWM 은 ZeroMQ 기본값이고 재전송은 없다. 늦게 붙은 구독자는 이전 메시지를 받지 않는다 |
| 좌표 | 원본 프레임의 픽셀. letterbox 변환은 추론 서버가 되돌려 놓는다 |
| `seq` | 프레임 계열(`FrameMsg`, `FrameReadyEvent`, `FocusScoreEvent`, `DetectionMsg`, `InferenceDetection`, `DetectionEvent`, `TargetEvent`)은 capture 가 1 부터 세는 프레임 번호를 이어받는다. `SoundEvent`, `CommandLog`, `Heartbeat` 는 발행자 자체 일련번호다 |
| `track_id` | 트래커가 1 부터 붙이는 정수. perception 이 재시작하면 1 부터 다시 센다 |
| `session_id` | 선택 필드. 비어 있으면 recorder 가 자신의 세션으로 적재한다 |

### 3.2 시계 규약

`ts_ns` 는 모두 나노초 정수다. 어느 시계인지는 값이 생기는 자리로 정해진다.

| 값 | 시계 | 찍는 곳 |
|---|---|---|
| `FrameReadyEvent`·`FocusScoreEvent`·`FrameMsg` 의 `ts_ns` | 단조 (`time.monotonic_ns`) | capture. 프레임을 슬롯에 쓴 직후 |
| `DetectionMsg.ts_ns` 와 그것을 이어받는 `InferenceDetection`·`DetectionEvent`·`TargetEvent`·`TrackLostEvent` 의 `ts_ns` | 단조 | inference. 추론이 끝난 시각. capture 와 perception 은 값을 그대로 넘긴다 |
| bd-audio 가 내는 `SoundEvent.ts_ns` | 단조 | audio |
| bd-api 가 내는 `SoundEvent.ts_ns` (천적음 재생 기록) | 벽시계 (`time.time_ns`) | api |
| `CommandLog` 의 `command_ts_ns`, `execution_ts_ns`, `ts_ns` | 벽시계 | control. 장치 호출 직전과 직후 |
| `PtzManualCommand.ts_ns`, `Heartbeat.ts_ns` | 벽시계 | 발행자 |
| DB `detections.ts_ns`, `sound_events.ts_ns` | 벽시계 | recorder. 행을 넣는 시각 |
| DB `control_commands.command_ts_ns`, `execution_ts_ns` | 벽시계 | control 이 찍은 값 그대로 |

1. 단조 값은 간격과 순서에만 쓴다. 날짜로 해석하지 않고 DB 에 넣지 않는다.
2. DB 의 시각은 전부 벽시계(epoch ns)다. 날짜 범위 조회와 반응 시간 계산이 이 값으로 된다.
3. 명령의 시각은 명령을 낸 프로세스가 찍는다. recorder 는 `command_ts_ns` 가 epoch 범위
   (2020-01-01 이후)이면 그대로 저장하고, 아니면 수신 시각으로 대체한다.
4. 프로세스 사이에서 프레임과 이벤트를 맞출 때는 시각이 아니라 `seq` 를 쓴다.
5. 수신 지연과 stale 판정은 수신 측이 자신의 단조 시계로 잰다.

---

## 4. 토픽과 포트

| 토픽 | 이벤트 | 발행 (bind) | 구독 | 발행 시점 |
|---|---|---|---|---|
| `frame.ready` | `FrameReadyEvent` | capture `:5559` | recorder, api | 프레임마다 |
| `capture.focus` | `FocusScoreEvent` | capture `:5559` | control | 2 프레임마다 |
| `inference.raw` | `InferenceDetection` | capture `:5556` | perception | 추론 응답마다. 박스가 없어도 낸다 |
| `perception.detection` | `DetectionEvent` | perception `:5557` | recorder, api | 그 프레임에서 매칭된 트랙마다 1 건 |
| `perception.target` | `TargetEvent` | perception `:5557` | control, api | 표적이 있는 프레임마다 1 건. 없으면 내지 않는다 |
| `perception.track_lost` | `TrackLostEvent` | perception `:5557` | recorder | 미검출이 10 프레임을 넘어 트랙을 폐기할 때 |
| `audio.event` | `SoundEvent` | audio `:5560` | recorder, api | threshold 를 넘은 분류(클래스별 debounce 1 초), 미달 청크는 5 초마다 probe |
| `audio.event` | `SoundEvent` | api `:5562` | recorder | 천적음을 재생할 때 |
| `control.command` | `CommandLog` | control `:5558` | recorder, api | 액추에이터 명령마다 |
| `control.command.manual` | `PtzManualCommand` | api `:5561` | control | 대시보드 조작마다 |
| `system.heartbeat` | `Heartbeat` | 컨테이너마다 `:5570` | api | 5 초마다 |
| `fusion.match` | `FusionMatch` | — | — | 스키마만 정의. 운영 구성에 발행자가 없다 |

- `control.command` 는 명령이 아니라 기록이다. 명령은 시리얼로 나가고, 이 토픽에는 무엇을
  언제 보냈고 응답까지 얼마나 걸렸는지가 실린다.
- `audio.event` 는 발행자가 둘이다. 마이크 분류와 천적음 재생 기록이 같은 스키마를 쓰고
  `class_name` 으로 구분된다.
- `control.command` 구독은 접두사 매칭으로 `control.command.manual` 도 포함한다. 두 토픽은
  서로 다른 발행 소켓(5558, 5561)에서 나가고, 구독자는 필요한 소켓에만 connect 한다.

---

## 5. 이벤트 필드

타입 표기는 Python 이다. `| None` 은 생략할 수 있는 필드다. `seq`·`ts_ns`·`session_id` 는
3 절의 규약을 따르며 제목 줄에 "공통"으로만 적는다. `BBox` 는 `x1, y1, x2, y2` (float) 다.

### 5.1 `FrameReadyEvent` — 공통: `seq`, `ts_ns`

| 필드 | 타입 | 뜻 |
|---|---|---|
| `shm_name` | str | 공유 메모리 이름 |
| `shm_offset` | int ≥ 0 | 슬롯 시작 위치 (바이트) |
| `shm_size` | int > 0 | 프레임 크기 (바이트). `height × width × channels` |
| `width`, `height` | int > 0 | 프레임 크기 (픽셀) |
| `channels` | int 1~4, 기본 3 | BGR |

### 5.2 `InferenceDetection` — 공통: `seq`, `ts_ns`

| 필드 | 타입 | 뜻 |
|---|---|---|
| `frame_width`, `frame_height` | int > 0 | 박스 좌표의 기준이 되는 프레임 크기 |
| `backend` | str | 추론 백엔드 이름 |
| `model_version` | int, 기본 0 | 모델 버전 |
| `latency_us` | int ≥ 0 | 프레임 로드와 추론에 걸린 시간 (마이크로초) |
| `boxes` | list[`InferenceBox`] | `bbox` (`BBox`), `cls` (int ≥ 0, 모델의 클래스 번호), `conf` (0~1) |

### 5.3 `DetectionEvent` — 공통: `seq`, `ts_ns`, `session_id`

| 필드 | 타입 | 뜻 |
|---|---|---|
| `track_id` | int | 트랙 번호 |
| `class_name` | `harmful_bird` \| `safe_bird` | 이 프레임의 판정 |
| `stable_class` | 위와 같음 \| None | 트랙의 최근 10 프레임 다수결 |
| `species` | str \| None | 종 키 (`crow`, `magpie`, …). 트랙의 다수결 |
| `confidence` | float 0~1 | 이 프레임의 신뢰도 |
| `bbox`, `area` | `BBox`, float ≥ 0 | 박스와 넓이 |
| `lifetime_frames` | int ≥ 1 | 트랙이 매칭된 프레임 수 |

### 5.4 `TargetEvent` — 공통: `seq`, `ts_ns`, `session_id`

| 필드 | 타입 | 뜻 |
|---|---|---|
| `track_id` | int | 표적 트랙 |
| `class_name` | `harmful_bird` \| `safe_bird` | 트랙의 `stable_class` |
| `threat_score`, `confidence` | float 0~1 | 표적 선정 점수, 신뢰도 |
| `center_x`, `center_y`, `bbox` | float, float, `BBox` | 박스 중심과 박스 |
| `lifetime_frames` | int ≥ 1 | 트랙이 매칭된 프레임 수 |
| `zoom_level` | float ≥ 1.0 | 줌 배율. 운영 구성에서는 1.0 |

### 5.5 `SoundEvent` — 공통: `seq`, `ts_ns`, `session_id`

| 필드 | 타입 | 뜻 |
|---|---|---|
| `class_name` | Literal 6 종 | `harmful_call`, `safe_call`, `mechanical`, `other` 는 마이크 분류. `predator_sound`, `predator_call` 은 천적음 재생 기록이고 api 는 `predator_sound` 를 쓴다 |
| `confidence` | float 0~1 | 신뢰도. probe 이벤트는 0.0 이고 천적음 판정은 이를 건너뛴다 |
| `species` | str \| None | 종 키. 영상과 같은 키를 쓴다. 재생 기록에서는 대상 종 |
| `raw_label`, `raw_rms`, `raw_peak` | str \| None, float \| None | 분류기의 top-1 이름과 입력 레벨. bd-audio 만 채운다 |
| `trigger_source`, `trigger_track_id` | `vision` \| `audio` \| None, int \| None | 재생 기록 전용. 재생을 일으킨 경로와, 영상이 일으켰을 때 그 트랙 |
| `doa_azimuth_deg` | float 0 ≤ x < 360 \| None | 도래 방향. 마이크 어레이용 예약 필드이고 현재 None |

### 5.6 `CommandLog` — 공통: `seq`, `ts_ns` (`execution_ts_ns` 와 같은 값), `session_id`

| 필드 | 타입 | 뜻 |
|---|---|---|
| `command_type` | `CommandType` | 아래 표 |
| `command_ts_ns`, `execution_ts_ns` | int | 장치 호출 직전과, 호출이 돌아온 직후 (벽시계) |
| `response_time_ms` | float ≥ 0 | 두 시각의 차. 명령 하나의 왕복 시간이다 (통합 시험 평균 1.87 ms). 탐지에서 방제까지의 반응 시간(평균 426 ms)은 이 필드가 아니라 DB 의 세 시각으로 계산한다 ([`evaluation.md`](./evaluation.md)) |
| `target_x`, `target_y`, `zoom_level` | int \| None, float \| None | 겨눈 좌표와 줌 배율 |
| `pwm_value` | int 0~255 \| None | 레이저 세기 |
| `error` | str \| None | 장치 호출이 실패했을 때의 사유 |
| `track_id` | int \| None | 자동 추적의 대상 트랙. 수동 조작과 `SAFE_STATE` 는 None |

| `command_type` | 뜻 |
|---|---|
| `PTZ_MOVE`, `PTZ_STOP` | 팬·틸트 이동과 정지 |
| `LASER_ON`, `LASER_OFF`, `LASER_PWM` | 레이저 켜기, 끄기, 세기 지정 |
| `ZOOM_MOVE`, `STEP_MOVE`, `STEP_STOP` | 카메라 줌, 렌즈 스텝모터 이동과 정지 |
| `AF_RUN`, `MCU_RESET` | 오토포커스 실행, 제어보드 비상 상태 해제 |
| `SAFE_STATE` | 팬·틸트 정지와 레이저 off 의 안전 상태를 적용한 기록 (표적 타임아웃, 종료) |
| `FOCUS_MOVE`, `SOUND_PLAY`, `RP2040_PING` | 예약. 운영 구성에 발행자가 없다 |

### 5.7 `PtzManualCommand` — 공통: `ts_ns`

| `kind` | 쓰는 필드 | 기록되는 `command_type` |
|---|---|---|
| `move` | `pan`, `tilt` (−63 ~ +63) | `PTZ_MOVE`, 둘 다 0 이면 `PTZ_STOP` |
| `stop` | — | `PTZ_STOP` |
| `zoom` | `zoom_direction` (+1 망원, −1 광각, 0 정지) | `ZOOM_MOVE` |
| `step` | `step_axis` (0 줌, 1 포커스), `step_dir` (−1, +1, 0 은 전체 정지), `step_count`, `step_speed_hz` (half-step 단위) | `STEP_MOVE`, `STEP_STOP` |
| `af` | — | `AF_RUN` |
| `mcu_reset` | — | `MCU_RESET` |

### 5.8 `TrackLostEvent`, `FocusScoreEvent`, `Heartbeat`, `FusionMatch`

| 이벤트 | 필드 |
|---|---|
| `TrackLostEvent` | `ts_ns`, `session_id`, `track_id` (int), `last_seen_seq` (int. 마지막으로 매칭된 프레임 번호), `last_class_name` (`harmful_bird` \| `safe_bird` \| None. 폐기 시점의 `stable_class`) |
| `FocusScoreEvent` | `seq`, `ts_ns`, `score` (float. 프레임 중앙 1/3 영역의 Laplacian 분산. 절댓값이 아니라 스윕 안의 상대 비교에 쓴다. [`autofocus.md`](./autofocus.md)) |
| `Heartbeat` | `seq`, `ts_ns`, `service` (str), `pid` (int), `status` (`ok` \| `degraded` \| `stopping`), `fps` (float \| None) |
| `FusionMatch` | `ts_ns`, `session_id`, `species`, `domain`, `detection_id`, `sound_event_id`, `vision_conf`, `audio_conf`, `fused_conf` (0~1), `combine_method` (기본 `max`), `ontology_version` (기본 1). 영상만, 음향만, 둘 다의 세 경우를 한 스키마로 표현한다 |

---

## 6. gRPC 서비스

| RPC | 형태 | 용도 |
|---|---|---|
| `DetectStream` | 양방향 스트림 `FrameMsg` → `DetectionMsg` | 운영 경로. capture 가 호출한다 |
| `DetectOnce` | unary | 단발 추론 |
| `GetModelInfo` | unary | 모델 이름, 버전, 입력 크기, 라벨 목록 |
| `Ping` | unary | nonce 반향과 서버의 단조 시각 |

```proto
// packages/proto/protos/inference.proto (발췌)
message FrameMsg {
  uint64      seq        = 1;   // 단조 증가 시퀀스
  uint64      ts_ns      = 2;   // CLOCK_MONOTONIC ns
  FrameFormat format     = 3;
  uint32      width      = 4;
  uint32      height     = 5;
  bytes  payload    = 6;        // 전송 모드 A: 인라인
  string shm_name   = 7;        // 전송 모드 B: 공유 메모리 참조
  uint64 shm_offset = 8;
  uint32 shm_size   = 9;
  Rect   roi        = 10;
}

message DetectionMsg {
  uint64        seq            = 1;   // 대응되는 FrameMsg.seq
  uint64        ts_ns          = 2;   // 추론 완료 시각
  uint64        latency_us     = 3;
  repeated Box  boxes          = 4;
  uint32        model_version  = 5;
  string        backend        = 6;
}
```

| 규칙 | 내용 |
|---|---|
| 운영 구성의 요청 | `format = FRAME_FORMAT_RAW_BGR`, `shm_*` 를 채우고 `payload` 는 비운다 |
| 서버의 프레임 선택 | `shm_name` 이 있으면 공유 메모리에서, 없으면 `payload` 에서 읽는다. `payload` 길이는 `height × width × 3` 이어야 한다 |
| 응답 결합 | `seq` 로 한다. 계약은 요청마다 응답 1 건을 보장하지 않는다. 현재 서버는 요청 순서대로 1 건씩 낸다 |
| `Box` | `x1`, `y1`, `x2`, `y2` (float, 원본 프레임 픽셀), `cls` (uint32), `conf` (float). `cls` 는 모델의 클래스 번호이고 종·도메인 매핑은 perception 의 label map 이 한다. 모델의 클래스 구성이 바뀌어도 메시지 정의는 그대로다 |
| 범위 | 구현된 형식은 `RAW_BGR` 이다. `RAW_RGB`, `NV12`, `H264`, `H265`, `JPEG` 는 enum 에 예약돼 있다 |

---

## 7. 공유 메모리 링

| 항목 | 값 |
|---|---|
| 구현 | `bd_shmframe.FrameRing`. POSIX 공유 메모리 세그먼트 하나 |
| 이름 | `bdcap_main` (`/dev/shm/bdcap_main`) |
| 슬롯 | 8 개. 크기는 `max_width × max_height × channels` 로 고정 |
| 운영 크기 | 1280 × 720 × 3 = 2,764,800 B/슬롯, 전체 22,118,400 B |
| 프레임 형식 | uint8, HWC, BGR. 세그먼트에 헤더는 없고 메타데이터는 메시지로 간다 |
| 슬롯 위치 | `offset = slot × slot_bytes`. 다음 슬롯은 `(slot + 1) mod slots` |
| writer / reader | bd-capture 하나 / bd-inference, bd-recorder, bd-api |
| 참조의 수명 | 슬롯 수 ÷ 프레임률 = 8 ÷ 5 fps = 1.6 초 |

```mermaid
sequenceDiagram
    participant CAP as bd-capture
    participant SHM as 공유 메모리 링
    participant INF as bd-inference
    participant RD as bd-recorder · bd-api
    participant PER as bd-perception
    CAP->>SHM: 프레임 N 을 다음 슬롯에 쓴다
    CAP->>RD: frame.ready seq=N, 슬롯 참조
    CAP->>INF: FrameMsg seq=N, 슬롯 참조
    RD->>SHM: attach, 읽기, close
    INF->>SHM: attach, 복사, close
    Note over INF: letterbox, TensorRT, NMS
    INF-->>CAP: DetectionMsg seq=N, ts_ns=추론 완료 시각
    CAP->>PER: inference.raw seq=N
    PER->>RD: perception.detection seq=N
    Note over RD: seq 로 프레임과 탐지를 결합한다
    Note over CAP,SHM: 프레임 N+8 이 같은 슬롯을 덮어쓴다
```

동시성 규칙은 다음과 같다. lock 과 seqlock 을 두지 않고 순서와 수명으로 일관성을 지킨다.

1. **writer 는 하나다.** `write` 는 dtype(uint8), 차원(3), 채널 수, 최대 크기를 검사하고
   위반이면 예외를 낸다.
2. **참조는 쓰기가 끝난 뒤에 발행하고, reader 는 받은 즉시 읽는다.** reader 가 쓰는 중인
   슬롯을 보는 경우가 없다. 슬롯은 8 프레임 뒤에 덮어쓰인다.
3. **reader 는 프레임마다 이름으로 attach 하고, 읽은 뒤 close 한다.** 핸들을 캐시하지 않는다.
   capture 가 재시작해 같은 이름의 세그먼트를 다시 만들어도 reader 는 다음 프레임부터 새
   세그먼트를 읽는다.
4. **close 뒤에 쓸 화소는 복사한다.** inference 는 프레임을 복사해 전처리하고, recorder 는
   링 버퍼에 복사하며, api 는 close 전에 JPEG 로 인코딩한다.
5. **세그먼트의 생성과 제거는 owner 만 한다.** capture 는 기동할 때 같은 이름의 남은
   세그먼트를 지우고 새로 만들며(`force=True`), 종료할 때 unlink 한다. owner 가 아닌
   프로세스의 `unlink` 는 `RuntimeError` 다.

---

## 8. WebSocket 봉투와 스트림 헤더

| 항목 | 값 |
|---|---|
| 경로 | `/ws/events` |
| 방향 | 서버 → 클라이언트. 클라이언트가 보낸 메시지는 읽지 않는다 |
| 봉투 | `{"topic": <토픽 문자열>, "event": <이벤트의 model_dump(mode="json")>}` |
| 실리는 토픽 (운영 구성) | `perception.detection`, `perception.target`, `control.command` |
| 순서 | ZeroMQ 수신 순서 그대로. 재전송과 과거 재생은 없다 |
| 인증 | 접근 제어를 켠 구성에서는 핸드셰이크에서 검사하고, 실패하면 close code 4401 로 닫는다 |

```json
{"topic": "perception.detection", "event": {"seq": 1234, "ts_ns": 52301112233445, "session_id": null, "track_id": 7, "class_name": "harmful_bird", "stable_class": "harmful_bird", "species": "magpie", "confidence": 0.81, "bbox": {"x1": 512.0, "y1": 300.5, "x2": 548.0, "y2": 341.0}, "area": 1458.0, "lifetime_frames": 5}}
```

영상과 박스를 한 채널로 받는 `/stream/sync.mjpeg` 는 `multipart/x-mixed-replace; boundary=frame`
이다. 파트마다 JPEG 한 장과 아래 헤더가 붙는다. `/stream/sync.jpg` 는 같은 헤더를 응답 헤더로 낸다 ([`dashboard.md`](./dashboard.md)).

| 헤더 | 뜻 |
|---|---|
| `X-Seq`, `X-Ts-Ns` | 프레임 번호와 `frame.ready` 의 `ts_ns` |
| `X-W`, `X-H` | 출력 프레임 크기. 운영 설정은 폭 800 |
| `X-Hold-Ms` | 탐지를 기다리며 프레임을 붙든 시간. 운영 설정 450 |
| `X-Dets` | 그 프레임의 탐지 목록. 한 줄 ASCII JSON 배열이고 원소는 `tid`, `cls`, `sp`, `conf`, `x1`, `y1`, `x2`, `y2` (출력 좌표계) |
| 질의 `burn=1` | 서버가 박스를 화소에 그려서 낸다 |

---

## 9. 스키마 변경 규칙

| 변경 | 규칙 |
|---|---|
| 필드 추가 | 기본값이 있는 선택 필드로 더한다. 기존 발행자는 고치지 않아도 된다 |
| 배포 | `extra="forbid"` 이므로 발행자와 구독자는 같은 버전이어야 한다. 이벤트를 주고받는 여섯 컨테이너는 같은 이미지에서 돌고, 이미지 재빌드와 스택 재시작으로 함께 바뀐다. 추론 이미지가 ZeroMQ 로 내는 것은 `Heartbeat` 하나다 |
| 이벤트 추가 | `Topic` 에 값을 더하고, 이벤트 클래스에 `topic` 을 지정하고, codec 등록표에 올린다. 등록이 빠지면 `decode` 가 `KeyError` 를 낸다 |
| Literal 값 추가 | `class_name`, `command_type`, `kind`, `status` 는 닫힌 집합이다. 새 값은 `events.py` 의 Literal 에 먼저 더한다 |
| proto | 새 필드는 새 번호로 더한다. 패키지 이름이 버전(`v1`)을 가진다 |
| DB 반영 | 이벤트 필드를 저장하려면 `bd_storage` 에 컬럼 추가 마이그레이션을 더한다 ([`architecture.md`](./architecture.md) 6 절) |
| 테스트 | 스키마 검증과 encode → decode 왕복 테스트가 있다 ([`testing.md`](./testing.md)) |
| 엄격한 검증의 근거 | 오류의 위치다. 필드 이름이 틀린 메시지가 기본값으로 조용히 통과하지 않고 수신 지점에서 검증 오류로 드러난다 |

---

## 10. 관련 문서

- [`architecture.md`](./architecture.md) — 프로세스 구조, 토폴로지와 포트, 배포, 저장, 런타임 설정
- [`perception.md`](./perception.md) · [`control.md`](./control.md) · [`audio.md`](./audio.md) ·
  [`recorder.md`](./recorder.md) — 이벤트를 내고 받는 프로세스의 설계
- [`dashboard.md`](./dashboard.md) · [`../firmware/esp32s3-ctrl.md`](../firmware/esp32s3-ctrl.md) — WebSocket 과 동기 스트림을 쓰는 화면, 제어보드 시리얼(hwlink) 프레임
- [`evaluation.md`](./evaluation.md) · [`results.md`](./results.md) · [`testing.md`](./testing.md) — 반응 시간 산출, 시험 결과, 테스트
