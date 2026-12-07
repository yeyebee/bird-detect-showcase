# Architecture

Jetson Orin Nano + 제어 MCU + USB 카메라·마이크 + Pelco-D PTZ + 800 mW 녹색 레이저.
개인 상생 프로젝트로 진행 중인 **KOLAS 인증 준비 조류 방제 시스템** 의 실제 운영 코드
설계 스냅샷.

> **v1.1 (2026-11) 표시에 대해.** 본문은 v1.0(2026-07) 시점의 기록이다. 그 뒤 바뀐
> 곳에는 `v1.1:` 로 시작하는 줄을 달았다. 가장 큰 변화는 제어 MCU 가 Arduino Mega
> 에서 ESP32-S3 제어보드로 바뀌고 PTZ 가 그 보드를 거치게 된 것, 추론 입력이 1280 이
> 된 것, 연속 녹화가 생긴 것이다. 전체 목록은 [`changes-v1.1.md`](./changes-v1.1.md).

읽어야 할 것:
- 왜 8 개 프로세스로 나눴는가 (그리고 왜 이게 하나의 파이썬 프로세스보다 유지 가능한가)
- ZMQ pub/sub 토폴로지 — 어느 서비스가 무엇을 발행/구독하는가
- Docker Compose + systemd 조합의 역할 분담
- SQLite WAL 저장 계층 (KOLAS 정량 증거 유지)
- Heartbeat 기반 서비스 감시

이 문서는 튜토리얼이 아니다. 이 저장소는 클론해서 그대로 돌아가지 않는다 (실 하드웨어
필요). 대신 "왜 이렇게 쪼갰는가" 의 근거를 읽는 용도.

---

## 1. 시스템 요구사항

### 실시간 예산

USB 카메라 640×480 @ 5–15 fps 캡처. `capture → inference → perception → control` 파이프라인
end-to-end **200 ms 이하** 목표 (레이저가 새의 반응 시간에 맞물려야 회피 자극이 됨).
Jetson Orin Nano 8 GB · 15 W 모드 기준:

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

24 시간 켜 두는 것을 전제로 설계. 그래서:
- **모든 프로세스가 격리된 컨테이너** — 하나가 죽어도 나머지 살아남는다
- **runtime 튜닝은 재시작 없이** — 슬라이더 · 종별 토글 · 클립 저장 스위치는 SQLite KV 로
  runtime_state 에 반영, 매 프레임 조회
- **디스크는 로테이션** — 로그 (json-file 30 MB × 3), 클립 (daily rotate systemd timer)
  - v1.1: 클립 로테이션은 recorder 안의 7 일 / 80 GB 보존 스윕으로 옮겼고, systemd
    타이머는 껐다. 두 정책이 같이 돌다 녹화본을 잃은 경위는 [`recorder.md`](./recorder.md).
- **네트워크 fallback** — LIVE LAN 이 죽으면 dispatcher hook 이 백업 AP 로 자동 전환

### 하드웨어 통합

한 노드에 4 종류의 서로 다른 시리얼/USB 디바이스:
- `/dev/video0` — USB webcam (V4L2)
- `/dev/snd` — USB mic + USB DAC/speaker (ALSA)
- `/dev/ttyTHS1` — Pelco-D PTZ 컨트롤러 (RS-485)
- `/dev/ttyCH341USB0` — Arduino Mega (USB-CDC, 레이저 릴레이 + stepper)

v1.1: 시리얼 장치는 **하나**로 줄었다. ESP32-S3 제어보드가 스텝모터·레이저와 함께
RS-485 를 갖고 있어, PTZ 프레임도 같은 USB 링크로 보내면 보드가 중계한다. 단일 owner
규칙은 그대로고 owner 도 여전히 bd-control 이다.

각 디바이스는 **단일 owner 컨테이너** 에만 mount. 시리얼 conflict 를 실제로 겪은 뒤 (bd-api
와 bd-control 이 같은 PTZ 를 동시에 열어 명령 순서가 섞임) 확정된 규칙.

---

## 2. 8 프로세스 파이프라인

### 왜 하나의 프로세스가 아닌가

Legacy 코드는 단일 Python 프로세스에 vision/audio/PTZ/laser/UI 를 다 얹었다. 세 가지 문제:

1. **CUDA 컨텍스트 하나에 tracker + UI 웹서버 + PTZ 시리얼이 붙어 있어**, PTZ 시리얼 hang
   한 번에 CUDA free 가 지연되고 그 다음 프레임이 밀림.
2. **부분 재시작이 불가능** — 오디오 백엔드만 교체하려면 전체를 내려야 함.
3. **의존성 지옥** — tflite-runtime 은 `numpy<2` 를 강제하고, ultralytics 최신은 `numpy>=2`
   를 요구. 한 venv 에 공존 불가.

지금은 8 개 프로세스로 나뉜다:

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

Core 5 개는 필수, `audio` · `control` 은 compose profile 로 옵션.

### 격리 편익

- **CUDA 사용은 bd-inference 만** — 모델 리로드/교체가 다른 서비스 무영향
- **TFLite 는 bd-audio 만** — `numpy<2` pin 이 다른 컨테이너에 안 새어들어감
- **재시작 격리** — `docker restart bd-audio` 로 오디오 백엔드만 스왑
- **로그 격리** — 컨테이너별 json-file 30 MB × 3 = 서비스당 ≤ 90 MB (24 h 무인 운영 실측)

### 이미지 공유

8 개 컨테이너가 모두 **같은 `birddetect:latest` 이미지 + 다른 entrypoint**. compose 의
`command:` 만 다르다. 이미지 빌드 1 회 → 8 개 서비스 커버.

---

## 3. ZMQ 토폴로지

TCP loopback 만 사용. 모두 pub/sub (요청-응답이 필요한 것은 gRPC 로 분리 — capture ↔
inference 만).

```
capture ─┬─ frame.ready ────────┐        (SHM zero-copy 시그널)
         │                      │
         │  gRPC bidi stream    │
         ▼                      │
    inference (TRT)             │
         │                      │
         │  inference.raw       │
         ▼                      │
    perception ── perception.detection ─┬─→ recorder ── SQLite + mp4
         │                              │
         │   perception.target          └─→ api (WS/UI, AudioBridge)
         ▼
    control (PTZ + laser)
         │
         └── control.command ───┬─→ recorder (명령 로그)
                                └─→ api (UI 명령 이력)

audio ── audio.event ─┬─→ api (AudioBridge → 종별 천적음 재생)
                      └─→ recorder (SoundEvent DB)

api ── control.command.manual ─→ control (운영자 수동 PTZ)
api ── audio.event(predator_sound) ─→ recorder (능동 재생 로그)

*  ── system.heartbeat ────────→ api (HeartbeatMonitor)
```

### 포트 규약

| 포트 | 발행자 | 토픽 |
|---|---|---|
| 5556 | capture | `inference.raw` (백엔드 결과) |
| 5557 | perception | `perception.detection`, `perception.target`, `perception.track_lost` |
| 5558 | control | `control.command` (실 실행 로그) |
| 5559 | capture | `frame.ready` (SHM 슬롯 메타) |
| 5560 | audio | `audio.event` |
| 5561 | api | `control.command.manual` (수동 PTZ) |
| 5562 | api | `audio.event` (능동 재생 echo) |
| 5570 | 모든 서비스 | `system.heartbeat` |
| 50051 | inference | gRPC (capture 만 client) |

### 왜 gRPC 를 vision 에만 썼는가

`capture → inference` 는 실 요청-응답 (프레임 1 → 박스 N). 대량 바이트 (SHM 참조) 이동에
멀티플렉스 스트림이 필요. 반면 나머지 pub/sub 관계는 pure fan-out 이라 ZMQ 가 더 가볍다.

---

## 4. 각 서비스 책임

### bd-capture
- V4L2 (`/dev/video0`) or 합성 프레임 소스
- 프레임을 **`/dev/shm` 링버퍼** 에 write (기본 8 슬롯, name `bdcap_main`)
- `FrameReadyEvent` (SHM name/offset/size 메타만) 을 PUB — 실 픽셀 데이터는 zero-copy
- gRPC bidi 로 inference 에 프레임 전달, 박스 결과를 다시 `inference.raw` 로 PUB
- SIGTERM 시 SHM 파일 정리 (2 차 안전망은 systemd `ExecStopPost` 에서 강제 rm)

### bd-inference
- gRPC 서버, worker pool (기본 4)
- 백엔드 3 종: `dummy` (빈 결과), `ultralytics` (Python), `trt` (TensorRT 엔진)
- 백엔드 스왑은 `BD_INFERENCE_EXTRA_ARGS` env 로 — 컨테이너 재빌드 불필요
- 5+ class YOLO TRT 엔진은 **FP32 강제** (자세한 이유는 `perception.md`)

### bd-perception
- SUB `inference.raw` → IoU greedy tracker → policy → PUB `perception.detection`/`.target`
- Track lifecycle 관리 (`max_missing_frames` 초과 시 `track_lost` 발행)
- runtime tuning: `perc.min_confidence`/`min_threat`/`min_lifetime`/`switch_margin` 을 매
  프레임 SQLite KV 에서 읽어 슬라이더 UI 즉시 반영

### bd-recorder
- SUB 다수 (`perception.*`, `control.command`, `audio.event`, `frame.ready`)
- 이벤트 → SQLite (WAL, `/data/db/main.sqlite`)
- 프레임 링버퍼 (SHM attach) 유지 → target 발생 시 **pre/post-roll mp4** 저장
- `runtime_state.recorder.clips_enabled` KV 토글로 실 mp4 저장 on/off (UI 재시작 없이)
- `track_lost` 를 소비해 최근 명령의 `chase_outcome` 을 `success`/`still_present` 마킹
- v1.1: 이벤트 클립과 별개로 **연속 녹화**(5 분 세그먼트)를 한다. 인코더는 ffmpeg
  libx264 서브프로세스, 보존은 7 일 / 80 GB 롤링이다. 공유 메모리는 이름을 캐시하지
  않고 프레임마다 attach 한다 (capture 재시작 뒤 정지 화면을 녹화하던 회귀).
  상세는 [`recorder.md`](./recorder.md)

### bd-api
- FastAPI · lifespan 안에서 HeartbeatMonitor · WSBridge · AudioBridge 시작
- MJPEG live view, WebSocket 이벤트 스트림, REST (녹화/튜닝/오디오 정책/wifi)
- **PTZ 는 단일 owner 원칙** — bd-api 는 시리얼을 열지 않음. 운영자 수동 명령은
  `control.command.manual` 로 PUB, bd-control 이 owner
- `/dev/snd` mount + `asound.conf` bind — dsnoop 로 bd-audio 와 마이크 shared read
- v1.1: 원격 시연용 동기화 스트림 `/stream/sync.mjpeg` 추가. 프레임을 고정 시간
  붙들었다가 같은 순번의 탐지 결과와 한 파트로 묶어 보낸다. 영상과 박스가 다른 경로로
  도착해 어긋나던 문제를 없앤다
- v1.1: 보드 상태·AF 상태·방제 반응 시간·통합 시험 패널 추가. 모두 KV 또는 DB 를
  읽기만 한다. 시리얼을 여는 프로세스는 늘지 않았다

### bd-audio
- USB mic → `SoundDeviceSource` (PortAudio) → `YAMNetOnnxClassifier` → `AudioPipeline`
- 결과를 `SoundEvent` 로 PUB (threshold 통과 시 + debug probe 5 초마다)
- ALSA default 를 `hw:0,0` 로 고정하는 `asound.conf` 를 bind mount 해야 안정 동작
  - v1.1: 카드 **번호**가 아니라 **이름**으로 지정한다. USB 장치를 꽂는 순서에 따라
    번호가 밀려 다른 장치를 여는 회귀가 있었다
- 상세는 `audio.md`

### bd-control
- SUB `perception.target` → PTZ 자동 추적 (Pelco-D over RS-485)
- SUB `control.command.manual` (bd-api 발) → 수동 PTZ (같은 시리얼)
- Arduino Mega USB-CDC → 레이저 릴레이 (blink 모드) + stepper
- 자동/수동 mediation 은 KV `ptz_auto_mode` (5 s TTL 캐시) 로 조회
- v1.1: PTZ writer 가 시리얼 직결에서 hwlink `PTZ_RAW` 로 바뀌었다 (보드가 RS-485 로
  중계). contrast AF 루프와 1 초 주기 보드 상태 폴링(`mcu.status` KV)이 추가됐다.
  전송 유실이 5 회 연속되면 스스로 종료해 컨테이너 재시작 정책에 복구를 맡긴다

### Arduino Mega firmware
- Jetson keepalive 를 **2 s** 안에 받지 못하면 **자율 watchdog** 이 레이저 강제 OFF
  (호스트 hang 시 레이저 방치 회귀 fix). 호스트는 매 1 s 재발송 → 안전 마진.
- 부팅 즉시 레이저 pin OFF (전원 인가 순간 GPIO float 방지)
- v1.1: ESP32-S3 제어보드 펌웨어로 교체. 위 두 규칙은 그대로 옮겼고, PTZ 중계와
  PTZ dead-man(이동 뒤 20 초 무명령이면 보드가 정지 프레임 전송)이 더해졌다.
  상세는 [`../firmware/esp32s3-ctrl.md`](../firmware/esp32s3-ctrl.md)

---

## 5. Docker + systemd 조합

### 각각의 역할

- **Docker Compose (`compose.jetson.yaml`)** — 컨테이너 정의 · 볼륨 · 디바이스 mount ·
  restart policy (`unless-stopped`) · 프로파일
- **systemd (`birddetect.service`)** — 부팅 시 `docker compose up`, 종료 시 `down`, SHM
  leak 청소, 키오스크 브라우저 재시작 트리거

역할이 겹치지 않는다. Systemd 는 **"스택 켜짐/꺼짐"** 만, 개별 컨테이너 재시작은 Docker
가 담당.

### 왜 systemd 를 안 없앴는가

Docker daemon 이 부팅 자동 시작이라 compose 만 있어도 `restart: always` 로 컨테이너는
올라온다. 그런데:

- **EnvironmentFile (`/etc/birddetect.env`)** 로딩 훅이 필요 — 카메라/마이크 활성화, TRT
  백엔드 스위치 같은 하드웨어 종속 설정은 노드마다 다름
- **`ExecStopPost` SHM 청소** — capture 가 grpc cancel 을 못 받고 죽으면 `/dev/shm/bdcap_main`
  leak. Docker restart 로는 청소 못 함 (컨테이너 root 가 만든 파일)
- **키오스크 pkill** — firefox --kiosk 를 종료해 자가복구 루프가 새 코드로 재기동

즉, systemd 는 "compose up/down 이 커버 못 하는 host-level 훅" 만 담당.

### Compose 프로파일

```
--profile core                → capture inference perception recorder api
--profile core --profile audio  → + bd-audio
--profile core --profile control → + bd-control
```

Audio/Control 은 하드웨어 (USB mic, Arduino, PTZ) 준비되지 않은 환경에서 자동 실패
않도록 opt-in.

### 재시작 정책

- 개별 컨테이너: `restart: unless-stopped` (Docker daemon)
- 전체 스택: `sudo systemctl restart birddetect`
- **`docker compose` 를 직접 호출하면 `EnvironmentFile` 이 안 읽혀** dummy/PTZ 가
  비활성화되는 회귀. 항상 systemctl 사용.

---

## 6. Storage 계층

### SQLite WAL

`/data/db/main.sqlite` 단일 파일. WAL 모드로 다수 writer (recorder) + 다수 reader
(api, perception 튜닝, audio bridge) 동시 접근.

WAL 을 고른 이유:
- **Zero-config replication 없음** — 단일 노드라 필요 없음
- **파일 하나** — SD 카드 백업/이전이 `cp` 한 줄
- **KOLAS 감사 시나리오** — 감사관에게 파일 하나 넘겨주면 종료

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

한 테이블에 (key, value, updated_ts_ns). 값은 문자열. 파서는 호출자 (bool/float/JSON).

이 패턴이 지배적으로 사용되는 이유:
- 새 UI 토글 추가 시 마이그레이션 불필요 — 그냥 새 key 쓰면 됨
- 서비스 간 latch: bd-api 가 write, bd-perception/bd-control/bd-audio 가 read (TTL 캐시)
- 재시작 지속: DB 파일이라 컨테이너 재시작 후에도 유지

주요 key:
- `perc.min_confidence`, `perc.min_threat`, `perc.min_lifetime`, `perc.switch_margin`
- `audio.capture_enabled`, `audio.playback_enabled`, `audio.harmful_response_enabled`
- `audio.playback_cooldown_sec`
- `recorder.clips_enabled`
- `ptz_auto_mode`
- v1.1: `laser.pwm`, `laser_auto_mode`, `mcu.status` (보드 상태), `af.status` (AF 진행)

### 데이터 무결성

- FK cascade — session 삭제 시 하위 detection/command/sound/clip 모두 삭제
- `ontology_version` 을 `fusion_matches` 에 박음 — 라벨 체계가 바뀌어도 과거 매칭 소급
  해석 가능
- `clips.feedback` 로 운영자가 정탐/오탐 태깅 → `export_field_data.py` 가 학습 디렉토리
  구조로 자동 export (다음 라운드 학습 입력)

---

## 7. Heartbeat 감시

### 발행측

모든 서비스 (`bd-capture`, `bd-inference`, `bd-perception`, `bd-recorder`, `bd-audio`,
`bd-control`) 가 `BD_HEARTBEAT_PUB=tcp://*:5570` 로 `Heartbeat` PUB. 서비스 이름, PID,
`status` (`ok`/`degraded`/`stopping`), 그리고 fps (해당 시).

### 구독측

bd-api 의 `HeartbeatMonitor` 가 모든 heartbeat 를 SUB, 마지막 도착 시각을 서비스별로
기록. Timeout (기본 5 s) 초과 시 status = `stale` 로 마킹.

UI 는 `/api/system/status` 를 폴링 → 각 서비스의 last-seen + fps 표시. 컨테이너가 죽었을
때 (docker restart 중) UI 에서 즉시 시각화.

### 왜 별도 supervisor 를 안 만들었는가

Docker 가 이미 프로세스 감시자. Heartbeat 는 "docker 관점 running 이지만 실제로는 hang"
(예: gRPC 데드락, PortAudio underrun 폭주) 을 detect 하는 상위 층 지표.

실 재시작 액션은 취하지 않는다 — UI 알림만. Auto-restart 를 붙이면 재시작 폭주 (systemd
kiosk unit 폭주 사고를 겪었기 때문에 신중) 위험이 있어 사람 판단을 유지.

---

## 8. 알려진 함정

- **HDMI USB dongle 을 audio + control 컨테이너 사이에서 재사용 금지** — `/dev/snd`
  전체 mount 는 `ipc: host` 없이는 dsnoop 이 안 붙음
- **Compose 직접 호출은 회귀** — `EnvironmentFile` 이 없어 dummy 백엔드로 fallback.
  `systemctl restart birddetect` 만 사용
- **5+ class YOLO TRT 엔진은 FP32** — FP16 sigmoid 가 saturate 하는 회귀 (`perception.md`)
- **onnxruntime + tflite-runtime 은 numpy pin 충돌** — bd-audio 이미지에 `numpy<2` 명시
- v1.1: **컨테이너의 장치 허용 목록은 기동 시점에 고정된다** — 뒤에 꽂힌 USB 오디오·
  시리얼 장치는 재시작 전까지 못 연다. udev 규칙이 해당 컨테이너를 재시작한다
- v1.1: **지우는 주체는 하나** — 보존 정책을 새로 넣을 때 옛 타이머를 끄지 않으면
  둘이 같은 파일을 지운다
- v1.1: **Dockerfile 레이어 순서** — 의존성 설치 뒤에 소스를 복사하게 바꿔, 코드만
  바뀐 빌드가 393 초에서 17 초가 됐다

---

## 참고

- `apps/perception/src/bd_perception/pipeline.py` — SUB→tracker→policy→PUB 실체
- `apps/api/src/bd_api/audio_bridge.py` — 이벤트 라우팅과 KV/species_active gate
- `infra/jetson/compose.jetson.yaml` — 컨테이너 정의 (주석에 각 옵션 근거)
- `infra/jetson/systemd/birddetect.service` — 부팅 훅
- `packages/messages/src/bd_messages/events.py` — 이벤트 스키마 (Pydantic v2)
- `packages/storage/src/bd_storage/schema.py` — v1→v11 마이그레이션
- v1.1 문서: [`changes-v1.1.md`](./changes-v1.1.md) · [`recorder.md`](./recorder.md) ·
  [`autofocus.md`](./autofocus.md) · [`evaluation.md`](./evaluation.md)
