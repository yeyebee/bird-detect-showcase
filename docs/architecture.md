# Architecture

하드웨어 구성은 Jetson Orin Nano, 제어 MCU, USB 카메라·마이크, Pelco-D PTZ, 800 mW
녹색 레이저다. 이 문서는 개인 상생 프로젝트로 진행 중인
**KOLAS 인증 준비 조류 방제 시스템**의 실제 운영 코드 설계를 담은 스냅샷이다.

> **v1.1 (2026-11) 표시에 대해.** 본문은 v1.0(2026-07) 시점의 기록이다. 그 뒤 바뀐
> 곳에는 `v1.1:` 로 시작하는 줄을 달았다. 가장 큰 변화는 제어 MCU 가 Arduino Mega
> 에서 ESP32-S3 제어보드로 바뀌고 PTZ 가 그 보드를 거치게 된 것, 추론 입력이 1280 이
> 된 것, 연속 녹화가 생긴 것이다. 전체 목록은 [`changes-v1.1.md`](./changes-v1.1.md).

이 문서에서 읽을 것은 다음과 같다.

- 왜 8 개 프로세스로 나눴는가, 그리고 왜 이것이 하나의 파이썬 프로세스보다 유지 가능한가
- ZMQ pub/sub 토폴로지: 어느 서비스가 무엇을 발행하고 구독하는가
- Docker Compose + systemd 조합의 역할 분담
- SQLite WAL 저장 계층 (KOLAS 정량 증거 유지)
- Heartbeat 기반 서비스 감시

이 문서는 튜토리얼이 아니다. 이 저장소는 클론해서 그대로 돌아가지 않는다. 실제
하드웨어가 필요하기 때문이다. 대신 "왜 이렇게 쪼갰는가" 의 근거를 읽는 용도다.

---

## 1. 시스템 요구사항

### 실시간 예산

USB 카메라를 640×480 @ 5–15 fps 로 캡처한다. `capture → inference → perception → control`
파이프라인은 end-to-end **200 ms 이하**가 목표다. 레이저가 새의 반응 시간에 맞물려야
회피 자극이 되기 때문이다. 아래 표는 Jetson Orin Nano 8 GB · 15 W 모드 기준이다.

v1.1: 지금은 1280×720 @ 5 fps 로 잡고 추론 입력도 1280 이다. 탐지에서 명령까지의
실측은 [`results.md`](./results.md) 에 있다. 평균 426 ms 이고, 그 대부분은 통신이
아니라 3 프레임 연속 확인에 쓰인다.

| 단계 | 백엔드 | 예산 |
|---|---|---|
| capture | V4L2 (opencv) | ≤ 20 ms |
| inference | TensorRT FP32 YOLOv11n | 30–60 ms |
| perception | IoU greedy tracker + policy | ≤ 5 ms |
| control | Pelco-D over RS-485 + Mega USB-CDC | 20–80 ms (기계 지연) |

v1.1: 추론 입력을 1280×1280 으로 올렸다. inference 실측은 p50 67 ms / p95 82 ms 로
표의 예산을 넘지만, 운영 프레임률이 5 fps 라 프레임 간격(200 ms) 안에 들어온다.
작은 새를 잡는 쪽을 택했다 ([`perception.md`](./perception.md)).

### 원격지 무인 운영

24 시간 켜 두는 것을 전제로 설계했다. 그래서 다음을 지킨다.

- 모든 프로세스는 격리된 컨테이너에서 돈다. 하나가 죽어도 나머지는 살아남는다.
- 실행 중 튜닝은 재시작 없이 한다. 슬라이더, 종별 토글, 클립 저장 스위치는 SQLite KV 로
  runtime_state 에 반영하고 매 프레임 조회한다.
- 디스크는 로테이션한다. 로그는 json-file 30 MB × 3 이고, 클립은 systemd 타이머가
  매일 로테이션한다.
  - v1.1: 클립 로테이션은 recorder 안의 7 일 / 80 GB 보존 스윕으로 옮겼고, systemd
    타이머는 껐다. 두 정책이 같이 돌다 녹화본을 잃은 경위는 [`recorder.md`](./recorder.md).
- 네트워크에는 fallback 이 있다. LIVE LAN 이 죽으면 dispatcher hook 이 백업 AP 로
  자동 전환한다.

### 하드웨어 통합

한 노드에 4 종류의 서로 다른 시리얼/USB 장치가 붙는다.

- `/dev/video0` — USB 웹캠 (V4L2)
- `/dev/snd` — USB 마이크 + USB DAC/스피커 (ALSA)
- `/dev/ttyTHS1` — Pelco-D PTZ 컨트롤러 (RS-485)
- `/dev/ttyCH341USB0` — Arduino Mega (USB-CDC, 레이저 릴레이 + 스텝모터)

v1.1: 시리얼 장치는 하나로 줄었다. ESP32-S3 제어보드가 스텝모터·레이저와 함께
RS-485 를 갖고 있어, PTZ 프레임도 같은 USB 링크로 보내면 보드가 중계한다. 단일 owner
규칙은 그대로고 owner 도 여전히 bd-control 이다.

각 장치는 **단일 owner 컨테이너**에만 마운트한다. 시리얼 충돌을 실제로 겪은 뒤에
확정한 규칙이다. bd-api 와 bd-control 이 같은 PTZ 를 동시에 열어 명령 순서가 섞인
일이 있었다.

---

## 2. 8 프로세스 파이프라인

### 왜 하나의 프로세스가 아닌가

Legacy 코드는 단일 Python 프로세스에 vision/audio/PTZ/laser/UI 를 모두 얹었다.
여기에 세 가지 문제가 있었다.

1. CUDA 컨텍스트 하나에 tracker + UI 웹서버 + PTZ 시리얼이 붙어 있었다. PTZ 시리얼이
   한 번 hang 하면 CUDA free 가 지연되고 그 다음 프레임이 밀렸다.
2. 부분 재시작이 불가능했다. 오디오 백엔드만 교체하려 해도 전체를 내려야 했다.
3. 의존성이 충돌했다. tflite-runtime 은 `numpy<2` 를 강제하고, ultralytics 최신은
   `numpy>=2` 를 요구한다. 한 venv 에 공존할 수 없다.

지금은 8 개 프로세스로 나뉜다. 컨테이너 일곱 개와 보드 펌웨어 하나다.

```
bd-capture     V4L2 → SHM ring → gRPC → 결과 PUB
bd-inference   gRPC 서버 (TRT / dummy / ultralytics 선택)
bd-perception  트래킹 + policy + target 선택
bd-recorder    이벤트 → SQLite + mp4 클립
bd-api         FastAPI (REST + WS) + AudioBridge + heartbeat monitor
bd-audio       마이크 → YAMNet+head → SoundEvent (선택)
bd-control     Pelco-D PTZ + Arduino Mega 레이저 (선택)
bd-*-firmware  Arduino Mega (자율 watchdog 포함, 별도 MCU)
```

v1.1: 마지막 두 줄의 MCU 는 ESP32-S3 제어보드다. 프로세스 구성은 그대로다.

Core 5 개는 필수이고, `audio` 와 `control` 은 compose profile 로 고르는 선택 사항이다.

### 격리 편익

- CUDA 는 bd-inference 만 쓴다. 모델을 리로드하거나 교체해도 다른 서비스에 영향이 없다.
- TFLite 는 bd-audio 만 쓴다. `numpy<2` pin 이 다른 컨테이너로 새어 들어가지 않는다.
- 재시작이 격리된다. `docker restart bd-audio` 로 오디오 백엔드만 교체한다.
- 로그가 격리된다. 컨테이너별 json-file 30 MB × 3 이므로 서비스당 ≤ 90 MB 다
  (24 h 무인 운영 실측).

### 이미지 공유

컨테이너들이 **같은 `birddetect:latest` 이미지**를 쓰고 entrypoint 만 다르다.
compose 에서는 `command:` 만 다르다. 이미지를 1 회 빌드하면 서비스를 모두 덮는다.

v1.1: 추론 서버만 TensorRT 런타임이 든 전용 이미지를 쓴다. 나머지 여섯은 그대로
한 이미지다.

---

## 3. ZMQ 토폴로지

TCP 만 쓴다. 컨테이너끼리는 Docker 네트워크의 서비스 이름으로 붙는다. 전부 pub/sub 이다. 요청-응답이 필요한 것은 gRPC 로 분리했는데,
capture 와 inference 사이뿐이다.

```mermaid
flowchart TD
    CAP["capture"]
    INF["inference<br/>TRT"]
    PER["perception"]
    CTL["control<br/>PTZ + laser"]
    REC["recorder"]
    API["api<br/>WS/UI, AudioBridge"]
    AUD["audio"]
    STORE["SQLite + mp4"]
    SVC["모든 서비스"]

    CAP <-->|"gRPC bidi stream"| INF
    CAP -->|"inference.raw"| PER
    CAP -->|"capture.focus<br/>선명도, 오토포커스용"| CTL
    CAP -->|"frame.ready<br/>SHM zero-copy 시그널"| REC
    CAP -->|"frame.ready<br/>SHM zero-copy 시그널"| API
    PER -->|"perception.detection"| REC
    PER -->|"perception.detection"| API
    PER -->|"perception.target"| CTL
    CTL -->|"control.command<br/>명령 로그"| REC
    CTL -->|"control.command<br/>UI 명령 이력"| API
    AUD -->|"audio.event<br/>AudioBridge 가 종별 천적음 재생"| API
    AUD -->|"audio.event<br/>SoundEvent DB"| REC
    API -->|"control.command.manual<br/>운영자 수동 PTZ"| CTL
    API -->|"audio.event(predator_sound)<br/>능동 재생 로그"| REC
    SVC -->|"system.heartbeat<br/>HeartbeatMonitor"| API
    REC --> STORE
```

화살표 라벨의 첫 줄은 토픽 이름이고, 둘째 줄은 그 메시지에 대한 설명이다. capture 와
inference 사이만 토픽이 아니라 gRPC 스트림이다. 추론 결과는 capture 가 받아서
`inference.raw` 로 다시 낸다. 토픽별 필드는 [`messages.md`](./messages.md) 에 있다.

### 포트 규약

| 포트 | 발행자 | 토픽 |
|---|---|---|
| 5556 | capture | `inference.raw` (백엔드 결과) |
| 5557 | perception | `perception.detection`, `perception.target`, `perception.track_lost` |
| 5558 | control | `control.command` (실 실행 로그) |
| 5559 | capture | `frame.ready` (SHM 슬롯 메타), `capture.focus` (선명도) |
| 5560 | audio | `audio.event` |
| 5561 | api | `control.command.manual` (수동 PTZ) |
| 5562 | api | `audio.event` (능동 재생 echo) |
| 5570 | 모든 서비스 | `system.heartbeat` |
| 50051 | inference | gRPC (capture 만 client) |

### 왜 gRPC 를 vision 에만 썼는가

`capture → inference` 는 실제 요청-응답이다. 프레임 1 개에 박스 N 개가 돌아온다.
대량 바이트 (SHM 참조) 이동에는 멀티플렉스 스트림이 필요하다. 반면 나머지 pub/sub
관계는 순수한 fan-out 이라 ZMQ 가 더 가볍다.

---

## 4. 각 서비스 책임

### bd-capture

- 프레임 소스는 V4L2 (`/dev/video0`) 또는 합성 프레임이다.
- 프레임을 `/dev/shm` 링버퍼에 쓴다. 기본 8 슬롯이고 이름은 `bdcap_main` 이다.
- `FrameReadyEvent` 를 발행한다. SHM name/offset/size 메타만 싣고, 실제 픽셀 데이터는
  zero-copy 다.
- gRPC bidi 로 inference 에 프레임을 전달하고, 박스 결과를 다시 `inference.raw` 로
  발행한다.
- SIGTERM 을 받으면 SHM 파일을 정리한다. 2 차 안전망으로 systemd `ExecStopPost` 가
  강제로 rm 한다.

### bd-inference

- gRPC 서버이고 worker pool 을 둔다 (기본 4).
- 백엔드는 3 종이다: `dummy` (빈 결과), `ultralytics` (Python), `trt` (TensorRT 엔진).
- 백엔드는 `BD_INFERENCE_EXTRA_ARGS` 환경변수로 바꾼다. 컨테이너를 다시 빌드할 필요가
  없다.
- 5+ class YOLO TRT 엔진은 FP32 를 강제한다. 자세한 이유는 `perception.md` 에 있다.

### bd-perception

- `inference.raw` 를 구독해 IoU greedy tracker 와 policy 를 거친 뒤
  `perception.detection`/`.target` 을 발행한다.
- 트랙의 수명 주기를 관리한다. `max_missing_frames` 를 넘으면 `track_lost` 를 발행한다.
- 실행 중에 튜닝할 수 있다. `perc.min_confidence`/`min_threat`/`min_lifetime`/`switch_margin` 을
  매 프레임 SQLite KV 에서 읽어 슬라이더 UI 의 값을 즉시 반영한다.

### bd-recorder

- 여러 토픽을 구독한다 (`perception.*`, `control.command`, `audio.event`, `frame.ready`).
- 이벤트를 SQLite 에 적재한다 (WAL, `/data/db/main.sqlite`).
- 프레임 링버퍼를 유지한다 (SHM attach). target 이 생기면 pre/post-roll mp4 를 저장한다.
- `runtime_state.recorder.clips_enabled` KV 토글로 실제 mp4 저장을 켜고 끈다
  (UI 재시작 없이).
- `track_lost` 를 소비해 최근 명령의 `chase_outcome` 을 `success`/`still_present` 로
  표시한다.
- v1.1: 이벤트 클립과 별개로 연속 녹화(5 분 세그먼트)를 한다. 인코더는 ffmpeg
  libx264 서브프로세스, 보존은 7 일 / 80 GB 롤링이다. 공유 메모리는 이름을 캐시하지
  않고 프레임마다 attach 한다 (capture 재시작 뒤 정지 화면을 녹화하던 회귀).
  상세는 [`recorder.md`](./recorder.md).

### bd-api

- FastAPI 다. lifespan 안에서 HeartbeatMonitor, WSBridge, AudioBridge 를 시작한다.
- MJPEG 라이브 뷰, WebSocket 이벤트 스트림, REST (녹화/튜닝/오디오 정책/wifi) 를 제공한다.
- **PTZ 는 단일 owner 원칙**을 따른다. bd-api 는 시리얼을 열지 않는다. 운영자의 수동
  명령은 `control.command.manual` 로 발행하고, owner 는 bd-control 이다.
- `/dev/snd` 를 마운트하고 `asound.conf` 를 bind 한다. dsnoop 으로 bd-audio 와 마이크를
  공유해서 읽는다.
- v1.1: 원격 시연용 동기화 스트림 `/stream/sync.mjpeg` 를 추가했다. 프레임을 고정 시간
  붙들었다가 같은 순번의 탐지 결과와 한 파트로 묶어 보낸다. 영상과 박스가 다른 경로로
  도착해 어긋나던 문제를 없앤다.
- v1.1: 보드 상태·AF 상태·방제 반응 시간·통합 시험 패널을 추가했다. 모두 KV 또는 DB 를
  읽기만 한다. 시리얼을 여는 프로세스는 늘지 않았다.

### bd-audio

- USB 마이크 입력이 `SoundDeviceSource` (PortAudio), `YAMNetOnnxClassifier`,
  `AudioPipeline` 을 차례로 거친다.
- 결과를 `SoundEvent` 로 발행한다. 발행 시점은 threshold 를 통과했을 때와 5 초마다의
  debug probe 다.
- ALSA default 를 `hw:0,0` 로 고정하는 `asound.conf` 를 bind mount 해야 안정적으로
  동작한다.
  - v1.1: 카드 번호가 아니라 이름으로 지정한다. USB 장치를 꽂는 순서에 따라
    번호가 밀려 다른 장치를 여는 회귀가 있었다.
- 상세는 `audio.md` 에 있다.

### bd-control

- `perception.target` 을 구독해 PTZ 로 자동 추적한다 (Pelco-D over RS-485).
- bd-api 가 보낸 `control.command.manual` 을 구독해 PTZ 를 수동으로 움직인다. 같은
  시리얼을 쓴다.
- Arduino Mega USB-CDC 로 레이저 릴레이 (blink 모드) 와 스텝모터를 제어한다.
- 자동/수동 중재는 KV `ptz_auto_mode` 를 조회해 정한다 (5 s TTL 캐시).
- v1.1: PTZ writer 가 시리얼 직결에서 hwlink `PTZ_RAW` 로 바뀌었다 (보드가 RS-485 로
  중계). contrast AF 루프와 1 초 주기 보드 상태 폴링(`mcu.status` KV)이 추가됐다.
  전송 유실이 5 회 연속되면 스스로 종료해 컨테이너 재시작 정책에 복구를 맡긴다.

### Arduino Mega firmware

- Jetson keepalive 를 2 s 안에 받지 못하면 **자율 watchdog** 이 레이저를 강제로
  OFF 한다. 호스트가 hang 했을 때 레이저가 방치되던 회귀에 대한 조치다. 호스트는
  1 s 마다 다시 보내 안전 마진을 둔다.
- 부팅 즉시 레이저 pin 을 OFF 한다. 전원이 인가되는 순간의 GPIO float 을 막기 위해서다.
- v1.1: ESP32-S3 제어보드 펌웨어로 교체했다. 위 두 규칙은 그대로 옮겼고, PTZ 중계와
  PTZ dead-man(이동 뒤 20 초 무명령이면 보드가 정지 프레임 전송)이 더해졌다.
  상세는 [`../firmware/esp32s3-ctrl.md`](../firmware/esp32s3-ctrl.md).

---

## 5. Docker + systemd 조합

### 각각의 역할

- Docker Compose (`compose.jetson.yaml`) 는 컨테이너 정의, 볼륨, 장치 마운트,
  restart policy (`unless-stopped`), 프로파일을 맡는다.
- systemd (`birddetect.service`) 는 부팅 시 `docker compose up`, 종료 시 `down`,
  SHM leak 청소, 키오스크 브라우저 재시작 트리거를 맡는다.

두 역할은 겹치지 않는다. systemd 는 **"스택 켜짐/꺼짐"** 만 맡고, 개별 컨테이너
재시작은 Docker 가 맡는다.

### 왜 systemd 를 안 없앴는가

Docker daemon 이 부팅 때 자동으로 시작하므로, compose 만 있어도 재시작 정책으로
컨테이너는 올라온다. 그런데 다음은 compose 만으로 되지 않는다.

- EnvironmentFile (`/etc/birddetect.env`) 을 읽어 들이는 훅이 필요하다. 카메라/마이크
  활성화, TRT 백엔드 스위치 같은 하드웨어 종속 설정은 노드마다 다르다.
- `ExecStopPost` 에서 SHM 을 청소한다. capture 가 grpc cancel 을 받지 못하고 죽으면
  `/dev/shm/bdcap_main` 이 leak 된다. 컨테이너 root 가 만든 파일이라 Docker restart
  로는 청소하지 못한다.
- 키오스크를 pkill 한다. firefox --kiosk 를 종료해, 자가복구 루프가 새 코드로
  재기동하게 한다.

즉 systemd 는 "compose up/down 이 처리하지 못하는 호스트 수준 훅" 만 맡는다.

### Compose 프로파일

```
--profile core                → capture inference perception recorder api
--profile core --profile audio  → + bd-audio
--profile core --profile control → + bd-control
```

audio 와 control 은 opt-in 이다. 하드웨어 (USB 마이크, Arduino, PTZ) 가 준비되지 않은
환경에서 자동으로 실패하지 않게 하기 위해서다.

### 재시작 정책

- 개별 컨테이너: `restart: unless-stopped` (Docker daemon)
- 전체 스택: `sudo systemctl restart birddetect`
- **`docker compose` 를 직접 호출하면 `EnvironmentFile` 이 읽히지 않아** dummy/PTZ 가
  비활성화되는 회귀가 난다. 항상 systemctl 을 쓴다.

---

## 6. Storage 계층

### SQLite WAL

`/data/db/main.sqlite` 단일 파일이다. WAL 모드라 쓰는 쪽(주로 recorder)과 읽는 쪽
(api, perception 튜닝, audio bridge)이 서로를 막지 않는다.

WAL 을 고른 이유는 다음과 같다.

- Zero-config replication 은 없다. 단일 노드라 필요 없다.
- 파일이 하나다. SD 카드 백업/이전이 `cp` 한 줄이다.
- KOLAS 감사 시나리오에 맞는다. 감사관에게 파일 하나를 넘겨주면 끝난다.

### 스키마 진화 (v1.0 까지 8 마이그레이션, v1.1 에서 11)

| ver | 추가 |
|---|---|
| v1 | `sessions`, `detections`, `control_commands`, `sound_events`, `clips` |
| v2 | `detections.species` 컬럼 (5+ class 모델 지원) |
| v3 | `clips.control_command_id` FK (방제 시점 영상 첨부) |
| v4 | `species_active` KV (종별 방제 토글) |
| v5 | `fusion_matches`, `non_event_observations` (audio+vision 융합, hard negative) |
| v6 | `clips.feedback` (운영자 정탐/오탐 태깅 — 재학습 입력) |
| v7 | `runtime_state` KV (PTZ 자동 모드, 클립 저장, 슬라이더 값 등 범용) |
| v8 | `control_commands.chase_outcome`/`track_id` (방제 → track_lost 매칭) |
| v9 | `clips.file_path` 인덱스 (보존 스윕의 행별 삭제가 recorder 를 막던 문제) |
| v10 | `sound_events.trigger_source`/`trigger_track_id` (천적음이 무엇에 반응해 나갔는지) |
| v11 | `sound_events.species` (음향 종 분류 집계) |

### runtime_state KV 패턴

한 테이블에 (key, value, updated_ts_ns) 를 둔다. 값은 문자열이다. 파싱은 호출자가
한다 (bool/float/JSON).

이 패턴을 주로 쓰는 이유는 다음과 같다.

- 새 UI 토글을 추가할 때 마이그레이션이 필요 없다. 새 key 를 쓰기만 하면 된다.
- 서비스 간 latch 가 된다. bd-api 가 쓰고 bd-perception/bd-control/bd-audio 가 읽는다
  (TTL 캐시).
- 재시작을 넘어 지속된다. DB 파일이라 컨테이너를 재시작한 뒤에도 값이 유지된다.

주요 key 는 다음과 같다.

- `perc.min_confidence`, `perc.min_threat`, `perc.min_lifetime`, `perc.switch_margin`
- `audio.capture_enabled`, `audio.playback_enabled`, `audio.harmful_response_enabled`
- `audio.playback_cooldown_sec`
- `recorder.clips_enabled`
- `ptz_auto_mode`
- v1.1: `laser.pwm`, `laser_auto_mode`, `mcu.status` (보드 상태), `af.status` (AF 진행)

### 데이터 무결성

- FK cascade 를 건다. session 을 삭제하면 하위 detection/command/sound/clip 이 모두
  삭제된다.
- `ontology_version` 을 `fusion_matches` 에 기록해 두었다. 라벨 체계가 바뀌어도 과거
  매칭을 소급해 해석할 수 있다.
- 운영자가 `clips.feedback` 으로 정탐/오탐을 태깅한다. `export_field_data.py` 가 이를
  학습 디렉토리 구조로 자동으로 내보내고, 이것이 다음 라운드 학습의 입력이 된다.

---

## 7. Heartbeat 감시

### 발행측

모든 서비스 (`bd-capture`, `bd-inference`, `bd-perception`, `bd-recorder`, `bd-audio`,
`bd-control`) 가 `BD_HEARTBEAT_PUB=tcp://*:5570` 로 `Heartbeat` 를 발행한다. 내용은
서비스 이름, PID, `status` (`ok`/`degraded`/`stopping`), 그리고 해당하는 경우 fps 다.

### 구독측

bd-api 의 `HeartbeatMonitor` 가 모든 heartbeat 를 구독해, 마지막 도착 시각을 서비스별로
기록한다. timeout (기본 5 s) 을 넘기면 status 를 `stale` 로 표시한다.

UI 는 `/api/system/status` 를 폴링해 각 서비스의 last-seen 과 fps 를 표시한다.
컨테이너가 죽었을 때 (docker restart 중) UI 에 바로 드러난다.

### 왜 별도 supervisor 를 안 만들었는가

Docker 가 이미 프로세스 감시자다. heartbeat 는 "docker 관점에서는 running 이지만
실제로는 hang" 인 상태를 잡아내는 상위 층 지표다. gRPC 데드락이나 PortAudio underrun
폭주가 그 예다.

실제 재시작은 하지 않고 UI 알림만 낸다. 자동 재시작을 붙이면 재시작이 폭주할 위험이
있어 사람의 판단을 남겨 두었다. systemd kiosk unit 폭주 사고를 겪었기 때문에 신중하게
정했다.

---

## 8. 알려진 함정

- HDMI USB 동글을 audio + control 컨테이너 사이에서 재사용하지 않는다. `/dev/snd`
  전체 마운트는 `ipc: host` 없이는 dsnoop 이 붙지 않는다.
- Compose 를 직접 호출하면 회귀가 난다. `EnvironmentFile` 이 없어 dummy 백엔드로
  fallback 한다. `systemctl restart birddetect` 만 쓴다.
- 5+ class YOLO TRT 엔진은 FP32 여야 한다. FP16 에서는 sigmoid 가 saturate 하는 회귀가
  있다 (`perception.md`).
- onnxruntime 과 tflite-runtime 은 numpy pin 이 충돌한다. bd-audio 이미지에 `numpy<2` 를
  명시한다.
- v1.1: 컨테이너의 장치 허용 목록은 기동 시점에 고정된다. 뒤에 꽂힌 USB 오디오·
  시리얼 장치는 재시작 전까지 못 연다. udev 규칙이 해당 컨테이너를 재시작한다.
- v1.1: 지우는 주체는 하나여야 한다. 보존 정책을 새로 넣을 때 옛 타이머를 끄지 않으면
  둘이 같은 파일을 지운다.
- v1.1: Dockerfile 레이어 순서에 주의한다. 의존성 설치 뒤에 소스를 복사하게 바꿔,
  코드만 바뀐 빌드가 393 초에서 17 초가 됐다.

---

## 참고

- `apps/perception/src/bd_perception/pipeline.py` — 구독에서 tracker, policy, 발행까지의
  실제 구현
- `apps/api/src/bd_api/audio_bridge.py` — 이벤트 라우팅과 KV/species_active gate
- `infra/jetson/compose.jetson.yaml` — 컨테이너 정의 (주석에 각 옵션의 근거)
- `infra/jetson/systemd/birddetect.service` — 부팅 훅
- `packages/messages/src/bd_messages/events.py` — 이벤트 스키마 (Pydantic v2)
- `packages/storage/src/bd_storage/schema.py` — v1 부터 v11 까지의 마이그레이션
- v1.1 문서: [`changes-v1.1.md`](./changes-v1.1.md) · [`recorder.md`](./recorder.md) ·
  [`autofocus.md`](./autofocus.md) · [`evaluation.md`](./evaluation.md)
