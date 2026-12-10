# Architecture — 시스템 아키텍처

> Jetson Orin Nano 한 대에서 도는 8 개 프로세스의 구조, 프로세스 사이의 데이터 평면, 배포 단위,
> 저장 계층을 적는다. 필드 단위의 계약은 [`messages.md`](./messages.md) 가 정본이고, 이 문서는
> 구조와 그 근거를 다룬다. 부품은 [`hardware.md`](./hardware.md), 모델은 [`models.md`](./models.md).

---

## 1. 개요

| 항목 | 값 |
|---|---|
| 역할 | 카메라 프레임과 마이크 입력에서 유해조류를 탐지·추적하고, 팬·틸트·레이저·천적음을 구동하며, 모든 사건을 기록한다 |
| 실행 단위 | 컨테이너 7 개 + 제어보드 펌웨어 1 개 |
| 컴퓨터 | NVIDIA Jetson Orin Nano Super 8 GB, JetPack 6 (L4T R36), 25 W 모드 |
| 입력 | USB UVC 카메라 1280×720 @ 5 fps, USB 오디오 어댑터의 마이크 입력 (16 kHz mono) |
| 출력 | Pelco-D 팬·틸트 명령, 레이저 PWM, 천적음 재생, SQLite 기록, mp4 영상, 대시보드 (HTTP 8080) |
| 프레임 전달 | POSIX 공유 메모리 링 8 슬롯. 메시지에는 화소 대신 슬롯 참조가 실린다 |
| 이벤트 전달 | ZeroMQ pub/sub over TCP, msgpack |
| 추론 호출 | gRPC 양방향 스트림 |
| 저장 | SQLite WAL 단일 파일 (스키마 v11), 영상은 ffmpeg libx264 mp4 |
| 배포 | Docker Compose + systemd, 이미지 2 종 |
| 프레임 간격 | 200 ms. 추론은 p50 67 ms / p95 82 ms |
| 탐지 → 제어보드 응답 | 평균 426 ms, 최대 598 ms (3 프레임 확정 포함) |

---

## 2. 구성 요소

| 구분 | 부품·라이브러리 | 설정 |
|---|---|---|
| 런타임 | Python 3.10, uv workspace | lock 파일 하나. 멤버 16 개 중 7 개가 컨테이너로 돈다 |
| 공용 이미지 | `arm64v8/python:3.10-slim-bookworm` 기반 | ffmpeg, v4l-utils, PortAudio, ALSA 플러그인 포함 |
| 추론 이미지 | `nvcr.io/nvidia/l4t-jetpack:r36.4.0` 기반 | TensorRT 10.x, CUDA 12.x, cuda-python 12 |
| 프레임 버스 | `multiprocessing.shared_memory` + numpy view | `/dev/shm`, 8 슬롯 × 2,764,800 B (약 22 MB) |
| 이벤트 버스 | pyzmq (≥ 25) PUB/SUB, msgpack (≥ 1.0), Pydantic v2 | TCP 포트 5556~5570 |
| RPC | grpcio (≥ 1.62), protobuf (≥ 4.25) | proto3 `birddetect.inference.v1`, 포트 50051 |
| 저장 | SQLite, ffmpeg libx264 | WAL, `synchronous=NORMAL`, `foreign_keys=ON`, `busy_timeout=5000`. 영상은 mp4 |
| 음향 런타임 | tflite-runtime (YAMNet), onnxruntime (head), PortAudio | `numpy<2` 고정, ALSA dsnoop 공유 캡처 |
| API | FastAPI, uvicorn | REST, WebSocket, MJPEG |
| 로그 | structlog JSON Lines → Docker json-file | 컨테이너당 10 MB × 3 파일 |
| 제어보드 링크 | pyserial, hwlink 바이너리 프레임 | USB-UART 115200 bps |

---

## 3. 프로세스 구조

### 3.1 프로세스와 책임

| 프로세스 | 받는 것 | 하는 일 | 내는 것 |
|---|---|---|---|
| `bd-capture` | 카메라 프레임 (OpenCV `VideoCapture`) | 프레임을 공유 메모리 링에 쓰고 슬롯 참조를 gRPC 로 보낸다. 돌아온 박스를 ZeroMQ 로 다시 발행한다. 2 프레임마다 중앙 1/3 영역의 Laplacian 분산을 낸다 | `frame.ready`, `capture.focus`, `inference.raw` |
| `bd-inference` | `FrameMsg` (gRPC) | 슬롯의 프레임을 복사해 letterbox, TensorRT 실행, NMS, 원본 좌표 복원 | `DetectionMsg` (gRPC) |
| `bd-perception` | `inference.raw` | 클래스 번호를 도메인·종으로 매핑, IoU greedy 트래커, 위협 점수, hysteresis 를 둔 표적 선정 | `perception.detection`, `perception.target`, `perception.track_lost` |
| `bd-control` | `perception.target`, `control.command.manual`, `capture.focus` | 추적 정책(EMA, deadzone)으로 팬·틸트 속도와 레이저를 정한다. contrast AF, 1 초 주기 보드 상태 폴링 | 제어보드 명령, `control.command`, KV `mcu.status`·`af.status` |
| `bd-audio` | 마이크 16 kHz, 1 초 청크 | YAMNet 임베딩 + head 분류, threshold 0.5, 클래스별 debounce 1 초 | `audio.event` |
| `bd-recorder` | `perception.detection`, `perception.track_lost`, `control.command`, `audio.event`, `frame.ready` | SQLite 적재, 이벤트 클립과 연속 녹화, 보존 스윕, 방제 뒤 트랙 소멸 판정 | SQLite 행, mp4 |
| `bd-api` | `perception.detection`, `perception.target`, `control.command`, `audio.event`, `frame.ready`, `system.heartbeat` | REST·WebSocket·MJPEG, 천적음 재생(AudioBridge), 서비스 감시, 런타임 설정 쓰기 | `control.command.manual`, `audio.event` (재생 기록), HTTP 8080 |
| 제어보드 펌웨어 | hwlink 프레임 | 스텝모터 2 축, 레이저 PWM, RS-485 중계, watchdog | ACK, STATUS |

### 3.2 분할 규칙

1. **장치마다 owner 는 하나다.** 카메라는 capture, GPU 는 inference, 제어보드 시리얼은
   control 이 연다. api 는 시리얼을 열지 않고 수동 조작을 `control.command.manual` 로
   위임한다. control 은 자동 추적과 수동 명령을 한 루프에서 차례로 처리한다. 보드로 가는
   명령은 링크 객체의 lock 안에서 송신과 응답 수신이 한 단위로 처리되어, PING 스레드와
   제어 루프의 프레임이 섞이지 않는다.
2. **화소를 읽는 프로세스와 판단하는 프로세스를 나눈다.** perception 은 박스 좌표만으로
   추적과 표적 선정을 한다. 공유 메모리에 붙지 않는다.
3. **추론은 gRPC 서비스 하나로만 노출한다.** 백엔드(`dummy`, `ultralytics`, `trt`)는 실행
   인자로 고른다. 결과는 capture 가 `inference.raw` 로 다시 발행하므로, 추론 서버의 위치나
   백엔드가 바뀌어도 ZeroMQ 쪽 배선은 그대로다.
4. **프로세스 사이에는 함수 호출도 공유 객체도 없다.** 계약은 네 패키지에 모여 있다:
   `bd_messages`(이벤트), `inference.proto`(RPC), `bd_shmframe`(프레임), `bd_storage`(DB).
5. **상태는 버스가 아니라 DB 에 둔다.** pub/sub 은 유실을 허용하는 통지 채널이다. 운영
   모드와 튜닝 값은 SQLite KV 에 두고 읽는 쪽이 주기적으로 조회한다(6.3 절).
6. **의존성은 이미지 단위로 격리한다.** TensorRT·CUDA 는 추론 이미지에만 있다.

### 3.3 장애 격리와 fail-safe

안전 동작은 한 계층에 의존하지 않는다. 호스트 프로세스와 펌웨어가 각자 타이머를 가진다.

| 계층 | 조건 | 동작 |
|---|---|---|
| `bd-control` | 자동 추적 중 `perception.target` 이 1.0 초 끊김 | 안전 상태를 적용하고 `SAFE_STATE` 를 기록한다 ([`control.md`](./control.md)) |
| `bd-control` → 보드 | 레이저 on 유지 중 | 1 초마다 on 을 다시 보낸다 (keepalive) |
| 제어보드 | 레이저 keepalive 가 2 초 끊김 | 펌웨어가 레이저를 끈다 |
| 제어보드 | PTZ 이동 명령이 20 초 동안 갱신되지 않음 | 펌웨어가 정지 프레임을 보낸다 (dead-man) |
| 제어보드 | 호스트 명령이 30 초 끊김 (유휴 때 PING 은 5 초 주기) | 펌웨어 watchdog 이 모든 출력을 멈춘다 |
| `bd-control` | 보드 전송 유실 5 회 연속 (1 초 주기 폴링) | 종료 코드 3 으로 끝난다. Docker 재시작 정책이 새 장치 노드로 다시 올린다 |

---

## 4. 데이터 평면

### 4.1 세 가지 전송

| 평면 | 싣는 것 | 전송 | 전달 성질 | 고른 근거 |
|---|---|---|---|---|
| 공유 메모리 링 | BGR 화소 (프레임당 2.76 MB) | `/dev/shm` 고정 슬롯 8 개, writer 1 · reader 3 | 최근 8 장을 보관한다. 참조는 1.6 초 동안 유효하다 | 초당 약 14 MB 의 화소를 소켓으로 직렬화하지 않는다. reader 는 필요한 프레임만 읽는다 |
| ZeroMQ pub/sub | 이벤트 (탐지, 표적, 명령 기록, 음향, heartbeat) | TCP, multipart 2 프레임, msgpack | at-most-once. 구독자가 느려도 발행자는 막히지 않는다 | fan-out 이 기본 형태이고, 최신 값이 지난 값보다 중요하다 |
| gRPC | 프레임 참조 → 박스 | HTTP/2 양방향 스트림 | 순서 보장. 응답이 요청의 `seq` 를 돌려준다 | 요청-응답 관계다. `FrameMsg` 가 슬롯 참조와 inline payload 를 모두 실을 수 있어 추론 서버를 다른 장비에 두는 구성도 같은 서비스 정의를 쓴다 |

control 과 제어보드 사이의 USB 시리얼(hwlink) 규약은 [`../firmware/esp32s3-ctrl.md`](../firmware/esp32s3-ctrl.md) 에 있다.

### 4.2 토폴로지

```mermaid
flowchart LR
    CAM["USB 카메라"] --> CAP["bd-capture"]
    MIC["USB 마이크"] --> AUD["bd-audio"]
    CAP -->|"쓰기"| SHM[("공유 메모리 링<br/>8 슬롯")]
    SHM -.->|"읽기"| INF["bd-inference<br/>TensorRT"]
    SHM -.->|"읽기"| REC["bd-recorder"]
    SHM -.->|"읽기"| API["bd-api"]
    CAP <-->|"gRPC 50051<br/>DetectStream"| INF
    CAP -->|"inference.raw"| PER["bd-perception"]
    CAP -->|"frame.ready"| REC
    CAP -->|"frame.ready"| API
    CAP -->|"capture.focus"| CTL["bd-control"]
    PER -->|"perception.detection<br/>perception.track_lost"| REC
    PER -->|"perception.detection<br/>perception.target"| API
    PER -->|"perception.target"| CTL
    CTL -->|"control.command"| REC
    CTL -->|"control.command"| API
    API -->|"control.command.manual"| CTL
    AUD -->|"audio.event"| REC
    AUD -->|"audio.event"| API
    API -->|"audio.event<br/>천적음 재생 기록"| REC
    CTL <-->|"USB 시리얼<br/>hwlink"| MCU["제어보드<br/>ESP32-S3"]
    REC --> DB[("SQLite WAL<br/>mp4")]
    API --> SPK["스피커"]
    API -->|"HTTP 8080"| UI["대시보드"]
```

실선은 메시지, 점선은 공유 메모리 읽기다. 그림에 없는 흐름이 둘 있다. 모든 컨테이너가
`system.heartbeat` 를 api 로 보내고(7 절), api·perception·control·recorder 가 같은 SQLite
파일을 연다(6 절).

프레임 하나의 경로는 capture → inference → capture → perception → control → 제어보드다.
recorder 와 api 는 `frame.ready` 로 같은 슬롯을 읽고, `perception.detection` 을 `seq` 로
프레임에 맞춘다. capture 는 박스가 없는 프레임도 `inference.raw` 로 내보낸다. 트래커가
프레임마다 한 걸음씩 나아가야 미검출 횟수를 셀 수 있기 때문이다. 메시지 순서는
[`messages.md`](./messages.md) 7 절의 그림에 있다.

### 4.3 포트

발행하는 쪽이 bind 하고 구독하는 쪽이 Docker 네트워크의 서비스 이름으로 connect 한다.
호스트로 여는 포트는 8080 하나다.

| 포트 | bind | 실리는 것 | connect |
|---|---|---|---|
| 5556 | capture | `inference.raw` | perception |
| 5557 | perception | `perception.detection`, `perception.target`, `perception.track_lost` | control, recorder, api |
| 5558 | control | `control.command` | recorder, api |
| 5559 | capture | `frame.ready`, `capture.focus` | recorder, api, control |
| 5560 | audio | `audio.event` (마이크 분류) | recorder, api |
| 5561 | api | `control.command.manual` | control |
| 5562 | api | `audio.event` (천적음 재생 기록) | recorder |
| 5570 | 컨테이너마다 | `system.heartbeat` | api |
| 50051 | inference | gRPC `Inference` 서비스 | capture |
| 8080 | api | HTTP, WebSocket, MJPEG | 브라우저 |

---

## 5. 배포 단위

### 5.1 이미지

| 이미지 | 쓰는 컨테이너 | 내용 |
|---|---|---|
| `birddetect:latest` | capture, perception, control, audio, recorder, api | slim Python 3.10 + uv workspace 전체. 컨테이너는 `command` 만 다르다 |
| `birddetect-inference:latest` | inference | L4T JetPack 기반. TensorRT 와 CUDA 를 쓰고 NVIDIA container runtime 으로 실행한다 |

공용 이미지의 레이어 순서는 의존성 선언 → 외부 의존성 설치 → 소스 복사 → workspace 멤버
설치다. 코드만 바뀐 빌드는 마지막 두 레이어만 다시 만들고 약 17 초에 끝난다. TensorRT
엔진 파일은 이미지에 넣지 않고 호스트 볼륨(`/var/lib/birddetect/models`)에서 읽는다.

### 5.2 컨테이너

| 컨테이너 | profile | `ipc: host` | 장치·볼륨 | 기동 순서 |
|---|---|---|---|---|
| `bd-inference` | core | 예 | 모델 디렉터리 (읽기 전용) | 가장 먼저. TCP 50051 healthcheck (10 초 간격) |
| `bd-capture` | core | 예 | `/dev/video0` | inference 가 healthy 가 된 뒤 |
| `bd-perception` | core | 아니오 | `/data` | capture 뒤 |
| `bd-recorder` | core | 예 | `/data` | perception 뒤 |
| `bd-api` | core | 예 | `/data`, `/dev/snd`, ALSA 설정, 호스트 DBus 소켓 | recorder 뒤. 호스트 포트 8080 |
| `bd-audio` | audio | 예 | `/dev/snd`, 모델 디렉터리, ALSA 설정 | 독립 |
| `bd-control` | control | 예 | `/data`, 제어보드 시리얼 | perception 뒤 |

모든 컨테이너의 공통 설정은 `restart: unless-stopped`, `init: true`, json-file 로그
10 MB × 3, `BD_HEARTBEAT_PUB=tcp://*:5570` 이다. `ipc: host` 는 두 가지를 위해 켠다.
capture 가 만든 공유 메모리 링에 다른 컨테이너가 붙는 것, 그리고 audio 와 api 가 ALSA
dsnoop 으로 같은 마이크를 함께 읽는 것이다. `audio` 와 `control` 은 장치가 연결된
노드에서만 켜는 profile 이다.
compose 의 기본값은 합성 프레임 소스와 빈 결과를 내는 dummy 추론이다. 카메라 소스와
해상도, 추론 이미지·런타임·백엔드, 음향·제어 인자, 영상 보존 한도(7 일 / 80 GB)는 노드의
환경 파일 `/etc/birddetect.env` 가 덮어쓴다. 인증에 쓰는 값도 환경 파일에만 둔다.

### 5.3 systemd 와 Docker 의 역할

| 주체 | 맡는 것 |
|---|---|
| systemd `birddetect.service` | 스택 전체의 on/off. 부팅 때 `docker compose up -d`, 정지 때 `down`. `Type=oneshot`, `RemainAfterExit=yes`, `docker.service` 뒤에 뜬다 |
| systemd `EnvironmentFile` | 환경 파일을 compose 의 변수 치환으로 넘긴다 |
| systemd `ExecStopPost` | 남은 공유 메모리 파일을 지운다 |
| Docker | 컨테이너별 재시작, 로그 회전, 장치와 볼륨, 기동 순서 |
| udev | USB 오디오나 제어보드가 다시 연결되면 해당 컨테이너를 재시작한다. 컨테이너의 장치 허용 목록이 기동 시점에 고정되기 때문이다 |

스택은 `systemctl restart birddetect` 로만 다시 올린다. 환경 파일이 이 경로에서만
적용된다. 공유 메모리 정리는 세 겹이다. capture 는 종료 신호를 0.5 초 안에 처리해 링을
unlink 하고, systemd 가 정지 뒤에 파일을 한 번 더 지우며, capture 는 기동할 때 같은 이름의
남은 세그먼트를 지우고 새로 만든다. 절차는 [`operations.md`](./operations.md).

---

## 6. 저장과 런타임 설정

### 6.1 SQLite WAL

DB 는 `/data/db/main.sqlite` 한 파일이다. 호스트의 `/var/lib/birddetect` 를 볼륨으로
붙인다. 연결을 열 때마다 아래 설정과 마이그레이션이 적용된다.

```python
# packages/storage/src/bd_storage/db.py (발췌)
conn = sqlite3.connect(str(p), isolation_level=None, check_same_thread=False)
conn.row_factory = sqlite3.Row
conn.execute("PRAGMA journal_mode=WAL")
conn.execute("PRAGMA synchronous=NORMAL")
conn.execute("PRAGMA foreign_keys=ON")
conn.execute("PRAGMA busy_timeout=5000")
migrate(conn)
```

| 결정 | 근거 |
|---|---|
| WAL | 이벤트 행의 적재는 recorder 에 몰려 있고 나머지 프로세스의 쓰기는 KV 갱신 같은 단문이다. 읽기가 쓰기를 기다리지 않는다 |
| `busy_timeout=5000` | 쓰기 경합은 오류가 아니라 최대 5 초의 대기가 된다 |
| 단일 파일 | 노드가 하나다. 백업과 이관이 파일 복사다 |
| 열 때마다 마이그레이션 | 어느 프로세스가 먼저 떠도 스키마가 맞는다. 컬럼 추가 단계는 존재 확인과 `INSERT OR IGNORE` 로 동시 기동에 안전하다 |
| 시각은 ns 정수 | 모든 `*_ts_ns` 컬럼은 epoch 나노초(벽시계)다. 날짜 범위 조회와 지연 계산이 정수 비교다 ([`messages.md`](./messages.md) 3.2 절) |

### 6.2 스키마

| 테이블 | 한 행 | 주요 컬럼 | 인덱스 | 도입·확장 |
|---|---|---|---|---|
| `sessions` | recorder 기동 한 번 | `start_ts_ns`, `end_ts_ns`, `status`, `total_harmful`, `total_safe`, `notes` | PK | v1 |
| `detections` | 프레임 안의 트랙 박스 하나 | `seq`, `ts_ns`, `track_id`, `class_name`, `stable_class`, `species`, `confidence`, `bbox_*`, `area`, `lifetime_frames` | (session, ts), (session, track), class, species | v1, v2 `species` |
| `control_commands` | 액추에이터 명령 한 건 | `command_type`, `command_ts_ns`, `execution_ts_ns`, `response_time_ms`, `pwm_value`, `error`, `track_id`, `chase_outcome` | (session, command_ts), type, track, chase_outcome | v1, v8 `track_id`·`chase_*` |
| `sound_events` | 음향 분류 또는 천적음 재생 한 건 | `ts_ns`, `class_name`, `confidence`, `species`, `trigger_source`, `trigger_track_id` | (session, ts), class | v1, v10 `trigger_*`, v11 `species` |
| `clips` | mp4 파일 하나 | `trigger_type`, `detection_id`, `sound_event_id`, `control_command_id`, `file_path`, `start_ts_ns`, `end_ts_ns`, `size_bytes`, `tagged`, `feedback` | (session, start_ts), trigger, file_path, command, feedback | v1, v3 명령 FK, v6 `feedback`, v9 경로 인덱스 |
| `species_active` | 종별 방제 on/off | `species` (PK), `active`, `updated_ts_ns` | PK | v4 |
| `fusion_matches` | 영상·음향 결합 결과 | `species`, `domain`, `detection_id`, `sound_event_id`, `fused_conf`, `ontology_version` | (session, ts), species | v5 |
| `non_event_observations` | hard negative 관측 | `modality`, `label`, `confidence`, `clip_path` | (session, ts), label | v5 |
| `runtime_state` | 런타임 설정 한 항목 | `key` (PK), `value`, `updated_ts_ns` | PK | v7 |

- 스키마는 v11 이다. v2~v11 의 모든 단계는 컬럼·테이블·인덱스를 더하기만 한다. 이전
  버전의 DB 파일은 열리는 순간 현재 스키마가 된다.
- `sessions` 를 지우면 하위 행이 함께 지워진다(`ON DELETE CASCADE`). `clips` 가 가리키는
  탐지·음향·명령은 `ON DELETE SET NULL` 이다.
- `detections` 에는 모든 종의 박스가 들어간다. 종별 토글(`species_active`)은 기록을 막지
  않는다. 클립 트리거(recorder)와 천적음 재생(api)이 이 표를 읽고, 등록되지 않은 종은 켜진
  것으로 본다.
- `control_commands.chase_outcome` 은 recorder 가 소급해 채운다. 방제 명령 뒤 10 초 안에
  그 트랙의 `perception.track_lost` 가 오면 `success`, 아니면 `still_present` 다.

### 6.3 런타임 설정 (KV)

`runtime_state` 는 `(key, value, updated_ts_ns)` 한 테이블이다. 값은 문자열이고 해석은 읽는
쪽이 한다. 쓰기는 `INSERT … ON CONFLICT(key) DO UPDATE` 한 문장이다. 없는 key 는 읽는 쪽의
기본값으로 동작한다.

| key | 쓰는 쪽 → 읽는 쪽 | 기본값 | 반영 시점 |
|---|---|---|---|
| `perc.min_confidence`, `perc.min_threat`, `perc.min_lifetime`, `perc.switch_margin` | api → perception | 0.0, 0.2, 3, 0.15 | 프레임마다 조회 |
| `ctrl.pan_multiplier`, `ctrl.tilt_multiplier`, `ctrl.smoothing_alpha` | api → control | 0.15, 0.15, 0.3 | 표적 이벤트마다, 유휴 때는 100 ms 마다 |
| `laser.pwm`, `laser.min_on_sec`, `laser_auto_mode`, `laser_manual_state` | api → control | (범위 0~255), 2.0, `auto`, `off` | 위와 같음 |
| `ptz_auto_mode` | api → control | `manual` | 표적 이벤트마다 조회. 읽기에 실패하면 `manual` 로 본다 |
| `audio.playback_enabled`, `audio.harmful_response_enabled`, `audio.playback_cooldown_sec` | api → api (AudioBridge) | 켜짐, 켜짐, 30 | 2 초 TTL 캐시 |
| `recorder.clips_enabled` | api → recorder | 꺼짐 | 2 초 TTL 캐시 |
| `recorder.continuous_until_ts_ns` | api → recorder | 없음 | 1 초 주기 조회 |
| `mcu.status` (JSON) | control → api | — | 1 초마다 갱신 |
| `af.status` (JSON) | control → api | — | AF 상태가 바뀔 때 |

설정은 재시작 없이 위 주기로 반영되고, 값이 DB 파일에 있으므로 컨테이너가 다시 떠도 마지막
설정으로 돈다. 새 설정은 새 key 이므로 마이그레이션이 필요 없다. 설정은 api 가 쓰고
나머지가 읽으며, 상태 보고(`mcu.status`, `af.status`)는 반대 방향이다.

---

## 7. 서비스 감시

| 항목 | 값 |
|---|---|
| 발행 | 컨테이너마다 daemon 스레드가 자기 `tcp://*:5570` 에 `Heartbeat` 를 낸다 |
| 주기 | 5 초 (`BD_HEARTBEAT_INTERVAL_SEC`) |
| 내용 | `service`, `pid`, `status` (`ok` · `degraded` · `stopping`), `fps`, `seq` |
| 종료 통지 | 정상 종료 때 `stopping` 을 한 번 더 낸다 |
| 수집 | api 의 `HeartbeatMonitor` 가 여섯 endpoint 에 connect 한다. api 자신은 조회 시점에 스스로를 기록한다 |
| stale 판정 | 마지막 수신 뒤 15 초 (주기의 3 배). 수신 시각은 api 자신의 단조 시계로 잰다 |
| 조회 | `GET /api/services`. 서비스별 `status`, `stale`, `age_ms`, `pid`, `seq` |

heartbeat 는 프로세스 생존과 네트워크 도달성을 나타낸다. 감시의 결과는 표시뿐이다.
프로세스 종료에 대한 재시작은 Docker 의 재시작 정책이 맡는다. 재시작 주체를 하나로 두어
두 감시자가 서로의 재시작을 유발하지 않게 한다.

---

## 8. 실시간 예산과 확인된 동작

### 8.1 프레임 간격 200 ms 의 배분

| 단계 | 프로세스 | 시간 | 구분 |
|---|---|---|---|
| 프레임을 슬롯에 쓰고 참조 발행 | capture | ≤ 20 ms | 설계 예산 |
| 복사, 전처리, TensorRT, NMS | inference | p50 67 ms, p95 82 ms | 실측 |
| 트래커, 표적 선정, 발행 | perception | ≤ 5 ms | 설계 예산 |
| 명령 송신 → 보드 ACK | control ↔ 제어보드 | 평균 1.87 ms | 실측 |

추론 p95 82 ms 는 프레임 간격의 41 % 다. 프레임 N 의 응답이 프레임 N+1 보다 먼저 나가므로
gRPC 스트림에 요청이 쌓이지 않는다. 공유 메모리 슬롯은 1.6 초 뒤에 덮어쓰이고, reader 가
슬롯을 읽는 시점은 그 프레임 간격 안이다.

### 8.2 탐지에서 방제까지

| 구간 | 값 | 구성 |
|---|---|---|
| 첫 탐지 프레임 → 제어보드 응답 (레이저) | 평균 426 ms, 최대 598 ms | 트랙 확정 3 프레임 (간격 2 개 = 400 ms) + 한 프레임의 처리 + 명령 왕복 약 2 ms |
| 2 초 이내 응답 | 유해조류 차시 8 / 8 | 기준 2 초 |
| 울음 분류 이벤트 → 천적음 재생 시작 | 평균 14 ms, 최대 25 ms | api 안의 구독 → 판정 → 재생 |
| 대시보드 동기 스트림의 고정 지연 | 450 ms | 프레임을 붙들어 같은 `seq` 의 탐지와 한 파트로 묶는다 |

반응 시간은 DB 의 벽시계 세 값으로 계산한다. 그 트랙의 연속 탐지 구간에서 첫 행의
`detections.ts_ns`, 명령의 `command_ts_ns`, 보드 응답의 `execution_ts_ns` 다. 대시보드와
평가 도구가 같은 산출 함수를 쓴다 ([`evaluation.md`](./evaluation.md)).

측정 조건: 추론 지연은 녹화 세그먼트를 입력 1280 엔진에 오프라인으로 넣어 같은 장치에서
잰 값이다. 반응 시간과 명령 왕복은 2026-11-26 통합 시험의 기록이다
([`results.md`](./results.md)). 설계 예산으로 적은 두 단계는 따로 재지 않았다.

---

## 9. 관련 문서

- [`messages.md`](./messages.md) — 토픽, 이벤트 필드, 시계 규약, gRPC, 공유 메모리 링의 계약
- [`hardware.md`](./hardware.md) · [`models.md`](./models.md) · [`../firmware/esp32s3-ctrl.md`](../firmware/esp32s3-ctrl.md) — 부품 구성, 모델 사양, 제어보드 펌웨어
- [`perception.md`](./perception.md) · [`control.md`](./control.md) · [`audio.md`](./audio.md) ·
  [`recorder.md`](./recorder.md) · [`dashboard.md`](./dashboard.md) — 프로세스별 설계
- [`operations.md`](./operations.md) · [`network.md`](./network.md) — 배포 절차와 네트워크
- [`evaluation.md`](./evaluation.md) · [`results.md`](./results.md) · [`testing.md`](./testing.md) — 평가 도구, 시험 결과, 테스트
