# Messages — 프로세스 사이를 오가는 것

여덟 프로세스는 서로의 함수를 부르지 않는다. 주고받는 것은 네 가지다.
ZeroMQ 이벤트, gRPC 프레임, 공유 메모리의 화소, 그리고 제어보드로 가는 시리얼 프레임.
이 문서는 앞의 셋의 필드를 표로 적는다. 시리얼 프레임은
[`firmware/esp32s3-ctrl.md`](../firmware/esp32s3-ctrl.md) 에 있다.

- 원 저장소 대응: `packages/messages/src/bd_messages/{events,topics,codec}.py`,
  `packages/proto/protos/inference.proto`, `packages/shmframe/src/bd_shmframe/ring.py`.
- 누가 누구에게 붙는지는 [`architecture.md`](./architecture.md) 3 절에 그림으로 있다.

---

## 1. 공통 규칙

| 규칙 | 내용 |
|---|---|
| 전송 단위 | ZeroMQ multipart 두 프레임. 첫 프레임이 토픽 문자열, 둘째가 본문 |
| 본문 | Pydantic 모델을 `model_dump()` 한 dict 를 msgpack 으로 직렬화 |
| 검증 | 모든 이벤트가 `extra="forbid"`, `frozen=True`. 모르는 필드가 오면 받는 쪽에서 검증 오류 |
| 시각 | `ts_ns` — 나노초 정수. 어느 시계인지는 아래 "시계가 둘이다" 참조 |
| 순서 | `seq` — 프레임 번호 또는 발행자 자체 번호 |
| 좌표 | 원본 프레임의 픽셀, float. 입력 크기 변환(letterbox)은 추론 쪽에서 되돌려 놓는다 |
| 토픽 이름 | 점으로 나눈 계층(`perception.target`). 구독은 접두사 매칭 |

```python
# packages/messages/src/bd_messages/codec.py (발췌)
def encode(event: BaseEvent) -> tuple[bytes, bytes]:
    topic = event.topic.value.encode("utf-8")
    payload = msgpack.packb(event.model_dump(mode="python"), use_bin_type=True)
    return topic, payload


def decode(topic_bytes: bytes, payload_bytes: bytes) -> BaseEvent:
    topic = Topic(topic_bytes.decode("utf-8"))
    cls = _REGISTRY[topic]                      # 토픽 → 이벤트 클래스
    data = msgpack.unpackb(payload_bytes, raw=False)
    return cls.model_validate(data)             # 스키마가 다르면 여기서 떨어진다
```

이벤트 클래스가 자기 토픽을 클래스 변수로 들고 있어서, 보내는 쪽은 토픽을 따로 적지
않는다. 받는 쪽은 토픽으로 클래스를 찾아 검증까지 한 번에 한다.

### 시계가 둘이다

`ts_ns` 라는 이름은 하나인데 시계는 둘이다. 처음부터 그렇게 설계한 것이 아니라
두 번 틀리고 나서 정리된 결과다.

| 어디의 시각 | 시계 | 까닭 |
|---|---|---|
| 프레임, 추론, 탐지, 표적 이벤트의 `ts_ns` | 단조 시계 (capture 가 프레임을 잡은 순간) | 간격과 지연을 재려고. 벽시계처럼 뒤로 가지 않는다 |
| DB 에 들어가는 탐지·음향의 시각 | 벽시계 (recorder 가 받은 순간) | 보고서가 날짜 범위로 조회하므로 |
| 명령 기록의 `command_ts_ns`, `execution_ts_ns` | 벽시계 (bd-control 이 찍는다) | 아래 두 번째 회귀 |

첫 번째는 2026-06 이다. 단조 시계 값을 그대로 DB 에 넣었더니, 날짜 범위로 조회하는
일일 보고서가 항상 0 건이었다. recorder 가 넣는 순간의 벽시계로 바꿨다.

두 번째는 2026-07 이다. 명령 시각도 같은 방식으로 recorder 가 덮어썼는데, 이벤트가
밀려 있으면 밀린 만큼 명령 시각이 늦게 찍혔다. 명령 시각은 명령을 낸 프로세스가
벽시계로 찍어 보내게 바꿨다.

방제 반응 시간은 DB 의 세 시각으로 계산한다. 그 트랙이 처음 탐지된 시각, 명령을 낸
시각, 보드가 답한 시각이다. [`evaluation.md`](./evaluation.md) 1.5 절 참조.

---

## 2. 토픽 한눈에

운영 구성(Jetson compose) 기준이다.

| 토픽 | 이벤트 | 보내는 쪽 | 받는 쪽 |
|---|---|---|---|
| `frame.ready` | `FrameReadyEvent` | bd-capture `:5559` | bd-recorder, bd-api |
| `capture.focus` | `FocusScoreEvent` | bd-capture `:5559` | bd-control (오토포커스) |
| `inference.raw` | `InferenceDetection` | bd-capture `:5556` | bd-perception |
| `perception.detection` | `DetectionEvent` | bd-perception `:5557` | bd-recorder, bd-api |
| `perception.target` | `TargetEvent` | bd-perception `:5557` | bd-control, bd-api |
| `perception.track_lost` | `TrackLostEvent` | bd-perception `:5557` | bd-recorder |
| `audio.event` | `SoundEvent` | bd-audio `:5560`, bd-api `:5562` | bd-recorder, bd-api |
| `control.command` | `CommandLog` | bd-control `:5558` | bd-recorder, bd-api |
| `control.command.manual` | `PtzManualCommand` | bd-api `:5561` | bd-control |
| `system.heartbeat` | `Heartbeat` | 서비스마다 `:5570` | bd-api |
| `fusion.match` | `FusionMatch` | (bd-fusion) | — |

몇 가지는 설명이 필요하다.

- **추론 결과를 capture 가 내보낸다.** 추론 서버는 gRPC 로 capture 에게만 답하고,
  capture 가 그 답을 `inference.raw` 로 다시 발행한다. 추론 서버를 다른 장비로 옮겨도
  ZeroMQ 쪽 배선이 바뀌지 않게 하려는 것이다.
- **`audio.event` 는 발행자가 둘이다.** 마이크 분류 결과는 bd-audio 가, 천적음을
  재생했다는 사실은 bd-api 가 같은 스키마로 낸다. `class_name` 으로 구분한다.
- **`control.command` 는 명령이 아니라 기록이다.** 실제 명령은 시리얼로 나가고,
  이 토픽에는 "무엇을 언제 보냈고 응답까지 몇 ms 걸렸는지"가 나간다. 수동 조작은
  반대 방향의 `control.command.manual` 로 들어온다. 시리얼 포트를 여는 프로세스는
  bd-control 하나뿐이다.
- **이름이 겹치는 두 토픽은 소켓이 다르다.** 접두사 매칭이라 `control.command` 를
  구독하면 `control.command.manual` 도 같이 걸린다. 둘은 서로 다른 발행 소켓
  (`:5558`, `:5561`)에서 나가므로 섞이지 않는다.
- **`fusion.match` 는 스키마와 코드만 있다.** 영상과 음향을 시간 창으로 묶는
  bd-fusion 은 운영 구성에 올리지 않았다.

---

## 3. 이벤트 필드

타입 표기는 Python 그대로다. `| None` 은 비어 있을 수 있다는 뜻이다.

### 3.1 `FrameReadyEvent` — 프레임이 공유 메모리에 올라왔다

화소는 싣지 않는다. 어디에 있는지만 알린다.

| 필드 | 타입 | 뜻 |
|---|---|---|
| `seq` | int | 프레임 번호 |
| `ts_ns` | int | 프레임을 잡은 시각 |
| `shm_name` | str | 공유 메모리 이름 |
| `shm_offset` | int ≥ 0 | 슬롯 시작 위치(바이트) |
| `shm_size` | int > 0 | 프레임 크기(바이트) |
| `width`, `height` | int > 0 | 프레임 크기(픽셀) |
| `channels` | int 1~4 | 기본 3 (BGR) |

### 3.2 `InferenceDetection` — 모델이 낸 박스 그대로

| 필드 | 타입 | 뜻 |
|---|---|---|
| `seq`, `ts_ns` | int | 대응하는 프레임의 번호와 시각 |
| `frame_width`, `frame_height` | int > 0 | 좌표의 기준이 되는 프레임 크기 |
| `backend` | str | 추론 백엔드 이름 |
| `model_version` | int | 모델 버전 |
| `latency_us` | int ≥ 0 | 추론에 걸린 시간(마이크로초) |
| `boxes` | list | 아래 `InferenceBox` 의 목록 |

`InferenceBox` 는 `bbox`(x1, y1, x2, y2), `cls`(모델의 클래스 번호), `conf`(0~1) 다.
클래스 번호를 종 이름으로 바꾸는 일은 perception 이 한다.

### 3.3 `DetectionEvent` — 트랙이 붙은 탐지 한 건

박스 하나에 이벤트 하나다. recorder 가 이것을 그대로 DB 에 넣는다.

| 필드 | 타입 | 뜻 |
|---|---|---|
| `seq`, `ts_ns` | int | 프레임 번호와 시각 |
| `session_id` | int \| None | 운영 세션 |
| `track_id` | int | 트래커가 붙인 번호 |
| `class_name` | `harmful_bird` \| `safe_bird` | 이 프레임의 판정 |
| `stable_class` | 위와 같음 \| None | 트랙 수명 동안의 다수결 |
| `species` | str \| None | 종 (`magpie`, `crow`, …) |
| `confidence` | float 0~1 | 신뢰도 |
| `bbox` | BBox | 픽셀 좌표 |
| `area` | float ≥ 0 | 박스 넓이 |
| `lifetime_frames` | int ≥ 1 | 트랙이 이어진 프레임 수 |

`class_name` 과 `stable_class` 를 따로 두는 까닭은 [`perception.md`](./perception.md)
의 safe_bird 오탐 경과에 있다. 한 프레임의 판정이 흔들려도 트랙의 판정은 흔들리지
않게 하려는 것이다.

### 3.4 `TargetEvent` — 지금 쫓을 하나

표적이 없으면 발행하지 않는다. control 은 이 이벤트가 1 초 끊기면 안전 상태로 간다.

| 필드 | 타입 | 뜻 |
|---|---|---|
| `seq`, `ts_ns` | int | 프레임 번호와 시각 |
| `session_id` | int \| None | 운영 세션 |
| `track_id` | int | 표적 트랙 |
| `class_name` | `harmful_bird` \| `safe_bird` | 트랙의 판정 |
| `threat_score` | float 0~1 | 표적 선정 점수 |
| `confidence` | float 0~1 | 신뢰도 |
| `center_x`, `center_y` | float | 박스 중심(픽셀) |
| `bbox` | BBox | 픽셀 좌표 |
| `lifetime_frames` | int ≥ 1 | 트랙이 이어진 프레임 수 |
| `zoom_level` | float ≥ 1 | 현재 줌 배율 |

### 3.5 `TrackLostEvent` — 트랙을 버렸다

| 필드 | 타입 | 뜻 |
|---|---|---|
| `ts_ns` | int | 버린 시각 |
| `session_id` | int \| None | 운영 세션 |
| `track_id` | int | 버린 트랙 |
| `last_seen_seq` | int | 마지막으로 매칭된 프레임 번호 |
| `last_class_name` | `harmful_bird` \| `safe_bird` \| None | 버릴 때의 판정 |

recorder 는 이 이벤트로 "그 트랙에 쏜 명령이 새를 쫓았다"고 표시한다. 새가 떠난
이유는 가리지 않는다. 화각 밖으로 걸어 나가도 쫓아낸 것으로 센다. 그래서 일일
보고서의 쫓아냄 비율은 [`results.md`](./results.md) 에 적은 단서와 함께 읽어야 한다.

### 3.6 `SoundEvent` — 들은 소리, 그리고 낸 소리

| 필드 | 타입 | 뜻 |
|---|---|---|
| `seq`, `ts_ns` | int | 발행자 자체 번호와 시각 |
| `session_id` | int \| None | 운영 세션 |
| `class_name` | 아래 여섯 중 하나 | 분류 |
| `confidence` | float 0~1 | 신뢰도 |
| `doa_azimuth_deg` | float \| None | 소리가 온 방향. 지금은 항상 비어 있다 |
| `species` | str \| None | 종. 영상 쪽과 같은 키를 쓴다 |
| `raw_label` | str \| None | 분류기의 원래 top-1 이름 |
| `raw_rms`, `raw_peak` | float \| None | 입력 레벨. 마이크 진단용 |
| `trigger_source` | `vision` \| `audio` \| None | 천적음을 일으킨 경로 |
| `trigger_track_id` | int \| None | 영상이 일으켰을 때 그 트랙 |

`class_name` 은 `harmful_call`, `safe_call`, `mechanical`, `other`(이상 마이크 분류),
`predator_sound`, `predator_call`(이상 스피커 재생) 가운데 하나다.

뒤의 두 필드는 나중에 붙였다. 천적음은 영상 탐지로도, 마이크가 들은 울음으로도
나간다. 둘을 구분해 두지 않으면 마이크가 일으킨 재생이 영상 트랙의 반응 시간에
잘못 붙는다. 기본값이 있는 선택 필드로 더했기 때문에 기존 발행자는 고치지 않아도
됐다.

### 3.7 `CommandLog` — 보낸 명령의 기록

| 필드 | 타입 | 뜻 |
|---|---|---|
| `seq` | int | bd-control 의 명령 번호 |
| `ts_ns` | int | `execution_ts_ns` 와 같은 값 |
| `session_id` | int \| None | 운영 세션 |
| `command_type` | 아래 목록 | 명령 종류 |
| `command_ts_ns` | int | 명령을 보내기 직전 |
| `execution_ts_ns` | int | 장치 호출이 돌아온 직후 |
| `response_time_ms` | float ≥ 0 | 둘의 차이 |
| `target_x`, `target_y` | int \| None | 겨눈 좌표 |
| `zoom_level` | float \| None | 줌 배율 |
| `pwm_value` | int 0~255 \| None | 레이저 세기 |
| `error` | str \| None | 실패했을 때 사유 |
| `track_id` | int \| None | 자동 추적일 때 대상 트랙. 수동과 안전 상태는 비어 있다 |

명령 종류는 `PTZ_MOVE`, `PTZ_STOP`, `LASER_ON`, `LASER_OFF`, `LASER_PWM`, `ZOOM_MOVE`,
`FOCUS_MOVE`, `STEP_MOVE`, `STEP_STOP`, `AF_RUN`, `SOUND_PLAY`, `MCU_RESET`,
`SAFE_STATE` 등이다.

`response_time_ms` 는 명령 하나를 보내고 답을 받는 데 걸린 시간이다. 일일 보고서의
"평균 응답 1.87 ms" 가 이 값의 평균이다. 시험 표의 "방제 반응 시간 426 ms" 는 다른
것으로, 새가 처음 탐지된 때부터 보드가 답할 때까지다. 같은 "응답"이라는 말이 두
자릿수 넘게 갈리는 이유가 이것이고, 426 ms 의 대부분은 3 프레임 연속 확인에 쓰인다.

### 3.8 `PtzManualCommand` — 대시보드의 수동 조작

`kind` 에 따라 쓰는 필드가 다르다.

| `kind` | 쓰는 필드 | 뜻 |
|---|---|---|
| `move` | `pan`, `tilt` (−63 ~ +63) | 짐벌 이동 |
| `stop` | — | 짐벌 정지 |
| `zoom` | `zoom_direction` (+1 망원, −1 광각, 0 정지) | 카메라 광학 줌 |
| `step` | `step_axis`, `step_dir`, `step_count`, `step_speed_hz` | 렌즈 줌·포커스 스텝모터 |
| `af` | — | 오토포커스 한 번 |
| `mcu_reset` | — | 제어보드 비상 상태 해제 |

모든 종류에 `ts_ns` 가 붙는다.

### 3.9 `FocusScoreEvent` — 화면 가운데의 선명도

| 필드 | 타입 | 뜻 |
|---|---|---|
| `seq`, `ts_ns` | int | 프레임 번호와 시각 |
| `score` | float | 가운데 영역의 Laplacian 분산. 클수록 선명 |

절댓값은 카메라와 해상도, 압축에 따라 달라진다. 임계값으로 쓰지 않고, 오토포커스가
스윕하면서 앞뒤 값을 비교하는 데만 쓴다. [`autofocus.md`](./autofocus.md) 참조.

### 3.10 `Heartbeat` — 살아 있다는 신호

| 필드 | 타입 | 뜻 |
|---|---|---|
| `seq`, `ts_ns` | int | 자체 번호와 시각 |
| `service` | str | 서비스 이름 |
| `pid` | int | 프로세스 번호 |
| `status` | `ok` \| `degraded` \| `stopping` | 상태 |
| `fps` | float \| None | 처리 속도 (해당하는 서비스만) |

### 3.11 `FusionMatch` — 영상과 음향의 결합 (운영 미사용)

| 필드 | 타입 | 뜻 |
|---|---|---|
| `ts_ns` | int | 결합 시각 |
| `session_id` | int \| None | 운영 세션 |
| `species` | str \| None | 종 |
| `domain` | `harmful_bird` \| `safe_bird` \| None | 판정 |
| `detection_id`, `sound_event_id` | int \| None | 근거가 된 탐지와 음향 이벤트 |
| `vision_conf`, `audio_conf` | float \| None | 각 신뢰도 |
| `fused_conf` | float 0~1 | 결합 신뢰도 |
| `combine_method` | str | 결합 방식. 기본 `max` |
| `ontology_version` | int | 종 목록 버전 |

영상만, 음향만, 둘 다의 세 경우를 한 스키마로 표현한다.

---

## 4. gRPC — 프레임을 보내고 박스를 받는다

capture 와 추론 서버 사이만 gRPC 다. 한 서비스 정의로 두 가지 배치를 받는다.

| 배치 | 프레임을 보내는 법 |
|---|---|
| 같은 보드 | 공유 메모리에 쓰고 `shm_name`, `shm_offset`, `shm_size` 만 보낸다. `payload` 는 비운다 |
| 다른 장비 | H.264 로 인코딩해 `payload` 에 싣는다. `shm_*` 는 비운다 |

운영은 앞의 것이다. 뒤의 것은 추론을 외부 GPU 로 옮길 때를 위해 열어 둔 자리다.
어느 쪽이든 perception 은 `inference.raw` 만 보므로 코드가 바뀌지 않는다.

```proto
// packages/proto/protos/inference.proto (발췌)
service Inference {
  rpc DetectStream(stream FrameMsg) returns (stream DetectionMsg);  // 운영 경로
  rpc DetectOnce(FrameMsg) returns (DetectionMsg);                  // 디버깅용
  rpc GetModelInfo(ModelInfoRequest) returns (ModelInfoResponse);   // 라벨 목록 조회
  rpc Ping(PingRequest) returns (PingResponse);
}

message FrameMsg {
  uint64      seq    = 1;   // 단조 증가 (드롭 추적)
  uint64      ts_ns  = 2;   // 프레임을 잡은 시각
  FrameFormat format = 3;
  uint32      width  = 4;
  uint32      height = 5;
  bytes  payload    = 6;    // 다른 장비일 때
  string shm_name   = 7;    // 같은 보드일 때
  uint64 shm_offset = 8;
  uint32 shm_size   = 9;
  Rect   roi        = 10;
}

message DetectionMsg {
  uint64       seq           = 1;   // 대응하는 FrameMsg.seq
  uint64       ts_ns         = 2;   // 추론이 끝난 시각
  uint64       latency_us    = 3;
  repeated Box boxes         = 4;   // x1, y1, x2, y2, cls, conf
  uint32       model_version = 5;
  string       backend       = 6;
}
```

`DetectStream` 은 프레임마다 답이 하나씩 온다고 약속하지 않는다. 모델이 느리면 건너뛸
수 있고, 그래서 답에 `seq` 를 실어 어느 프레임의 것인지 맞춘다.

박스의 `cls` 는 모델의 클래스 번호 그대로다. 번호를 종으로 바꾸는 표는 perception 이
들고 있어서, 모델을 바꿔 클래스 구성이 달라져도 메시지 정의는 그대로였다.
`GetModelInfo` 는 서버에 구현해 두었지만 운영 경로에서는 부르지 않는다.

---

## 5. 공유 메모리 — 화소는 복사하지 않는다

1280×720 BGR 한 장은 약 2.8 MB 다. 이것을 초당 다섯 장씩 소켓으로 세 프로세스에
보내는 대신, capture 가 공유 메모리의 고정 슬롯 링에 쓰고 나머지는 붙어서 읽는다.

| 항목 | 값 |
|---|---|
| 슬롯 수 | 8 |
| 쓰는 쪽 | bd-capture 하나 |
| 읽는 쪽 | bd-inference, bd-recorder, bd-api |
| 위치를 알리는 것 | gRPC `FrameMsg` 와 ZeroMQ `frame.ready` |

읽는 쪽이 받은 화소는 복사본이 아니라 창(view)이다. 슬롯이 한 바퀴 돌아 덮어쓰이기
전까지만 유효하므로, 오래 들고 있을 프레임은 읽는 쪽이 복사한다. 5 fps 에 슬롯 8 개면
한 슬롯이 1.6 초 뒤에 덮어쓰인다.

이 구조에서 두 번 넘어졌다.

- **종료할 때 남는다.** capture 가 gRPC 응답을 기다리다 종료 신호를 놓치면 공유
  메모리가 지워지지 않고 남았다. 응답 소비를 별도 스레드로 빼서 종료 신호가 0.5 초
  안에 처리되게 고쳤고, systemd 가 종료 뒤에 한 번 더 지운다.
- **다시 만들면 옛것을 읽는다.** capture 가 재시작해 같은 이름으로 다시 만들면,
  이름으로 붙어 있던 recorder 는 지워진 옛 메모리를 계속 읽었다. 화면이 멈춘 채
  녹화되는 것으로 드러났다(2026-11-08). 지금은 다시 붙고, 회귀 테스트가 있다.

---

## 6. 브라우저로 가는 것

bd-api 가 ZeroMQ 이벤트를 WebSocket 으로 옮긴다. 본문은 JSON 이고 껍데기는 하나다.

```json
{"topic": "perception.detection", "event": {"seq": 1234, "track_id": 7, "...": "..."}}
```

`event` 안은 3 절의 필드 그대로다. 대시보드가 박스를 그리고 로그를 채우는 데 쓴다.
영상과 박스의 시차를 맞추는 방법은 [`dashboard.md`](./dashboard.md) 에 있다.

---

## 7. 스키마를 바꿀 때

모르는 필드를 거부하게 해 두었으므로, 필드 하나를 더하면 옛 코드로 도는 구독자는
그 이벤트를 전부 버린다. 엄격한 쪽을 고른 이유는 반대의 경우가 더 나쁘기 때문이다.
필드 이름을 잘못 쓴 발행자가 조용히 기본값을 내보내는 것을 막는다.

대신 다음을 지킨다.

1. 이벤트를 주고받는 서비스는 같은 이미지에서 돈다. 이미지를 다시 만들고 스택을
   통째로 재시작하면 양쪽이 함께 바뀐다. 추론 서버만 GPU 용 이미지를 따로 쓰는데,
   이쪽이 ZeroMQ 로 내는 것은 `Heartbeat` 하나다.
2. 새 필드는 기본값이 있는 선택 필드로 더한다. 3.6 의 `trigger_source` 가 그 예다.
3. 이벤트를 새로 만들면 codec 의 등록표에 올린다. 빠뜨리면 받는 쪽이 토픽을 찾지
   못해 바로 드러난다.
4. 스키마와 직렬화는 왕복 테스트가 있다. [`testing.md`](./testing.md) 참조.
