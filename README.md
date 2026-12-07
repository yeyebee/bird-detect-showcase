# Bird Detect — 엣지 AI 조류 방제 시스템 (Showcase)

Jetson Orin Nano 위에서 카메라·마이크로 유해조류를 실시간 감지·추적하고,
PTZ·800 mW 녹색 레이저·스피커(천적음) 로 방제하는 시스템의 설계·구현 스냅샷.

- **개인 상생 프로젝트** — 지역 농가 조수해(鳥獣害) 실증을 목표로 개인 시간에 만든
  엣지 AI 실증기.
- **KOLAS 인증 준비** 를 염두에 두고 정량 로그(SQLite + 이벤트 트리거 클립) 부터
  설계.
- 라벨링은 **협력 라벨링 팀** 과 함께 진행 (수 천 장 vision + 수 천 클립 audio).

> 이 저장소는 **실 개발 저장소의 스냅샷** 입니다. 클론해서 그대로 돌리는 튜토리얼은
> 아니며, 설계 결정·구현 회고를 참조·인용하기 위한 공개판입니다.
> 릴리스 태그: `v1.1-blog` (2026-11 갱신). 블로그 원문 시점의 스냅샷은 `v1.0-blog`
> (2026-07) 로 남아 있습니다.

**v1.1 에서 바뀐 것** — 제어 MCU 를 Arduino Mega 에서 ESP32-S3 제어보드로 교체,
추론 입력 640 → 1280, 비전 모델 r4 → r6, 연속 녹화·보존·이관, contrast AF 재설계,
평가 도구와 대시보드 통합 시험. 한 장 요약은
[`docs/changes-v1.1.md`](./docs/changes-v1.1.md).

---

## 시스템 개요

### 하드웨어 스택

- **컴퓨트**: Jetson Orin Nano Super 8 GB (JetPack 6.x)
- **센싱**: USB 3.0 카메라 (하드웨어 최대 1920×1080 30 fps, 추론 입력은 1280×1280 letterbox · 5 fps — v1.0 은 640×640), USB 마이크 (16 kHz mono 캡처 — YAMNet 입력 규격)
- **제어보드**: ESP32-S3 (USB 시리얼, `esp32s3-ctrl` 펌웨어) — 협력 하드웨어 팀 제작
  - 줌·포커스 스텝모터 × 2, 끝단 스위치 × 4, 레이저 PWM (LEDC 1 kHz), RS-485
  - v1.0 은 Arduino Mega 2560 리그 (`bd-mega-stepper` 펌웨어)
- **PTZ**: RS-485 Pelco-D 돔 카메라 — 제어보드가 중계 (v1.0 은 USB-RS485 동글 직결)
- **자극기**: 800 mW 녹색 레이저 (constant-current driver, PWM dimming),
  액티브 스피커 (천적음·경보음)
- **네트워크**: 이더넷 → Wi-Fi client → AP fallback (3-tier)

### 소프트웨어 스택

| 레이어 | 선택 | 근거 |
|---|---|---|
| OS | Ubuntu 22.04 (JetPack 6.x) | Orin Nano 공식 지원 |
| 추론 (vision) | YOLOv11n → ONNX → **TensorRT (FP32)** | 5+ class sigmoid 회귀 방지 (FP16 saturate) |
| 추론 (audio) | **YAMNet 임베딩 + Dense head (ONNX)** | pretrained 임베딩 + 소량 head 만 fine-tune |
| 트래커 | ByteTrack (ultralytics 내장) | 다수결 종 안정화 + track_id 기반 마리 수 |
| MCU 펌웨어 | ESP32-S3 + PlatformIO (v1.0: Arduino Mega) | 스텝 펄스·끝단 검사·watchdog 을 호스트와 분리 |
| 녹화 | ffmpeg libx264 서브프로세스 | 연속 녹화 + 7 일/80 GB 롤링 보존 |
| IPC 로컬 | POSIX SHM (frame) + ZMQ msgpack (event) | 큰 데이터 zero-copy, 이벤트 broadcast |
| IPC 추론 | gRPC (UDS local / TCP remote) | transport-agnostic — 로컬↔외부 GPU 오프로딩 코드 동일 |
| Web API | FastAPI + WebSocket + MJPEG | 라이브 상태·프리뷰·PTZ·wifi 관리 통합 |
| DB | SQLite WAL | KOLAS 정량 로그, 재시작 안전 |
| 오케스트레이션 | Docker Compose + systemd oneshot | 8 프로세스 격리 + 부팅 자동 기동 |

### 파이프라인 (8 프로세스)

```
                                        ┌───────────────┐
                                        │  bd-audio     │  YAMNet ONNX
                                        │  (mic PCM)    │─ ZMQ ─┐
                                        └───────────────┘       │
                                                                ▼
┌──────────┐   gRPC   ┌────────────┐  ZMQ  ┌────────────┐  ZMQ  ┌──────────┐
│bd-capture│─ frame ─►│bd-inference│─ det ►│bd-perception│─ tgt ►│bd-control│
│  (v4l2)  │  SHM +   │  YOLO TRT  │  raw  │ tracker +   │       │  policy  │
└──────────┘  stream  └────────────┘       │ label_map   │       └────┬─────┘
     │                                     └─────┬───────┘            │
     │ frame.ready (5559)                        │ detection (5557)   │ command (5558)
     │                                           ▼                    ▼
     │                    ┌────────────────────────────────────────────┐
     │                    │ bd-recorder — 이벤트 트리거 클립 + SQLite   │
     │                    └────────────────────────────────────────────┘
     │                                           ▲
     ▼                                           │ WS / MJPEG / REST
┌──────────────────────────────────────────────────────────────────────┐
│ bd-api  (FastAPI + WSBridge + AudioBridge + FrameSource + Heartbeat) │
│         ├─ /api/system/wifi/*  (컨테이너 nmcli via DBus)             │
│         └─ AudioBridge: 종별 predator sound 매핑 + 4-gate cooldown   │
└──────────────────────────────────────────────────────────────────────┘
       │
       └─ 하드웨어 액추에이터: bd-control → 제어보드 hwlink (USB 시리얼)
                                               ├─ 스텝모터 · 레이저
                                               └─ PTZ Pelco-D (보드가 RS-485 로 중계)
                                          → 스피커 (ALSA dsnoop, mic 와 공유)
```

- **경계 원칙**: `perception` 은 프레임을 만지지 않음(박스 좌표만). `control` 은
  policy 만 결정하고 액추에이터 호출은 얇게. `recorder` 는 저장만.
- **장애 격리**: 추론 SEGV 가 레이저 ON 을 유지한 채 멈추는 시나리오는 제어보드의
  자율 keepalive watchdog (2 s) 로 차단. PTZ 도 이동 명령 뒤 20 초 동안 새 명령이
  없으면 보드가 스스로 정지시킨다 (v1.1).

---

## 핵심 기술 결정 (요약)

- **YOLOv11n vs v8/v10**: v11n 유지 — Jetson TRT 변환 검증 완료, v10 NMS-free head
  는 검증 안 됨. 5+ class 는 **FP32 필수** (FP16 sigmoid 채널이 dynamic range 밖에서
  saturate → confidence 0.012 vs 정상 0.94 회귀 박제).
- **YAMNet base + trained head**: 43 MB TFLite base 는 freeze, 1024-dim embedding →
  Dense(256, ReLU) → dropout(0.3) → softmax head 만 ONNX 로 학습. 각 종별 300+ 클립,
  non-event (농기계·바람·비·사람 목소리·무음) 도 동량으로 라벨링.
- **Late fusion 준비**: vision/audio 모달리티가 같은 **species ontology yaml** 을 공유
  (`data/ontology/birds.v1.yaml`). fusion_matches 테이블에 `ontology_version` FK 로
  역추적 (KOLAS 데이터 무결성).
- **PTZ 옵션 B**: bd-control 이 시리얼 owner, bd-api 는 ZMQ PUB 로 manual 명령만
  발행 → 시리얼 단일 소유 + auto/manual KV 로 중재.
- **레이저 blink 모드**: 정적 CW 대비 움직이는 광점이 회피 반응 유도에 유리. 안전
  등급(IEC 60825-1) 은 피크 출력이라 등급 동일. `off_ms` 는 Mega keepalive(2 s) 보다
  짧게 강제해 firmware 자율 off 회귀 방지.
- **AP fallback + NM dispatcher**: 부팅 시 LAN→Wi-Fi→AP fallback. LIVE 상태에서 LAN
  케이블 제거 이벤트를 NetworkManager dispatcher 로 잡아 fallback 재실행 (2026-07-13
  회귀 fix — docker veth 를 실 이더넷으로 오판하던 필터 버그 포함).
- **호스트 볼륨 원칙**: `data/ontology`, `data/sounds`, `models/` 는 컨테이너 이미지에
  포함하지 않음. host `/var/lib/birddetect/` 볼륨으로 별도 sync (rebuild 후에도 유지).

v1.1 에서 더한 결정:

- **프레임 규약을 지켜 MCU 를 바꿨다**: hwlink 바이너리 프레임을 유지하고 `PTZ_RAW`
  하나를 더했다. 호스트 쪽 변경은 PTZ writer 하나였다.
- **입력 해상도가 먼저**: 프레임에서 25×30 px 인 새는 640 입력으로는 임계값을 내려도
  안 잡혔다. 같은 가중치의 1280 엔진은 잡았다 (p50 22 → 67 ms, 5 fps 예산 안).
- **검증 점수보다 운영 입력**: 검증 mAP50 이 가장 높은 r5 는 배경을 새로 잡는 회귀가
  있어 배포하지 않았다. 원인 클래스를 덜고 현장 배경 음성을 넣은 r6 를 배포했다.
- **AF 는 한 방향 접근 + 관측 기반 도착 판정**: 초점 폭이 100 스텝 미만인데 반전
  유격이 500 스텝을 넘었다. 유격을 보정하지 않고 경로에서 뺐다.
- **지우는 주체는 하나**: 녹화 보존은 recorder 의 7 일/80 GB 스윕만 맡는다. 옛
  타이머와 같이 돌다 녹화본을 잃었다.
- **시험 절차는 서버가 쥔다**: 통합 시험은 설정 변경·재생·복구를 서버가 하고, 횟수는
  실제 건수 그대로 기록한다.

---

## 저장소 안내

### 구조 (원 저장소 기준)

```
apps/                 실행 프로세스 (capture / inference / perception / audio /
                                    control / recorder / api / fusion)
packages/             공유 라이브러리 (bd_messages / bd_storage / bd_telemetry ...)
firmware/esp32s3-ctrl ESP32-S3 제어보드 펌웨어 (PlatformIO) — 운영
firmware/mega-stepper Arduino Mega 펌웨어 (PlatformIO, C++17) — v1.0 리그
tools/eval/           녹화본 평가 도구 (박스 영상 · 검토 시트 · 지연 집계)
tools/field/          현장 재생 시험 도구
infra/jetson/         compose, systemd, network fallback, kiosk autostart
infra/training/       LS 라벨 pull + YOLO/YAMNet 학습 + promote gate
data/ontology/        종 ontology yaml (single source of truth)
docs/                 설계·회고·시연 준비 문서
```

### 이 저장소에 포함된 것

- 이 `README.md` — 프로젝트 정체성 + 시스템 개요
- `blog-post.md` — 3 개월 개발 회고 (아키텍처·회귀·시연)
- `docs/architecture.md` — 8-프로세스 파이프라인 · ZMQ 토폴로지 · Docker + systemd · SQLite 스키마 진화
- `docs/perception.md` — YOLOv11n + TRT FP32 · label_map 진화 (r1 → r6) · safe_bird 오탐 회귀 서사 · 입력 1280 전환
- `docs/audio.md` — YAMNet base + head · AudioBridge 4-gate · 회귀 5종 · 3-layer debug 인프라
- `docs/control.md` — PTZ Pelco-D · Laser CW / Blink · Manual override · Cooldown / Keepalive
- `docs/network.md` — LAN → Wi-Fi → AP fallback · NM dispatcher · veth 오판 회고
- `docs/datasets.md` — 7-class vision + 12-class audio · 라벨링 정책 · 재학습 자동화
- `firmware/README.md` — (v1.0 리그) Mega D8 CMD_SET_LASER 프로토콜 · Keepalive watchdog · Emergency 상태

v1.1 에서 추가:

- `docs/changes-v1.1.md` — v1.0 이후 석 달의 변경 한 장 요약 · 새 회귀 목록 · 남은 과제
- `firmware/esp32s3-ctrl.md` — ESP32-S3 제어보드 펌웨어 · 끝단 스위치 규칙 · PTZ 중계와 dead-man · 보드 교체 회고
- `docs/autofocus.md` — 초점 곡선 실측 · 100/25 스텝 스윕 · 한 방향 접근 · 도착 판정
- `docs/recorder.md` — libx264 연속 녹화 · 7 일/80 GB 보존 · PC 이관 · 회귀 3 종
- `docs/evaluation.md` — 녹화본 평가 도구 · 대시보드 10 차시 통합 시험의 절차와 판정 규칙 (측정값 없음)

### 이 저장소에 포함되지 않은 것

- 실 모델 가중치 (`*.pt`, `*.engine`, `*.onnx`)
- 라벨링 데이터 (LS 원본 이미지·오디오)
- 자격증명 (환경변수 값, 인증서, tunnel token, AP password 등)
- 대상 지역/파트너/개인 식별 정보
- 제어보드의 회로·핀맵 (보드 설계 측 자료)
- 시험 측정값과 시험용 영상·음원

---

## 문서 인덱스 (원 저장소 참조 항목)

원 저장소의 `docs/` 트리에는 다음이 있으며, 이 showcase 는 그 요지를 회고 형식으로
정리합니다.

- 설계 합의서 (프로세스 토폴로지·데이터 흐름·시나리오)
- 네트워크 fallback 셋업 (LAN → Wi-Fi → AP)
- 오디오/비전 데이터 수집 가이드 (라벨링 표준·품질 기준)
- 학습 파이프라인 (LS SQLite → export → fine-tune → promote gate → 배포)
- Mega 펌웨어 wiring / 레이저 wiring
- 원격 접속 방식 (Cloudflare tunnel 프록시 + LAN SSH)
- 작업 로그 (하드웨어 인식 트러블슈팅 실기록)

---

## 라이선스

MIT License. `LICENSE` 파일 참조.

## 인용

이 프로젝트의 설계·구현을 참고하실 경우 아래처럼 인용해 주시면 감사합니다.

```
Bird Detect — 엣지 AI 조류 방제 시스템 (showcase snapshot, v1.1-blog, 2026-11).
개인 상생 프로젝트, 협력 라벨링 팀 지원.
```

블로그 포스트 전문은 [`blog-post.md`](./blog-post.md) 를 참조하세요.
