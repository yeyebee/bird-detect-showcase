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
> 릴리스 태그: `v1.0-blog`.

---

## 시스템 개요

### 하드웨어 스택

- **컴퓨트**: Jetson Orin Nano Super 8 GB (JetPack 6.x)
- **센싱**: USB 3.0 카메라 (하드웨어 최대 1920×1080 30 fps, 파이프라인은 640×640 5–15 fps 로 다운샘플·리사이즈), USB 마이크 (16 kHz mono 캡처 — YAMNet 입력 규격)
- **PTZ**: RS-485 Pelco-D 돔 카메라 (USB-RS485 동글 직결)
- **모터·엔드스탑·레이저 스위칭**: Arduino Mega 2560 (USB-CDC, `bd-mega-stepper` 펌웨어)
  - 줌·포커스 STEP/DIR × 2, 엔드스탑 × 4, 레이저 PWM (D8, Timer2 ~490 Hz)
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
| MCU 펌웨어 | Arduino Mega + PlatformIO C++17 | 하드 리얼타임 (STEP 펄스 μs) + watchdog |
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
       └─ 하드웨어 액추에이터: bd-control → Mega hwlink (USB-CDC)
                                          → PTZ Pelco-D (RS-485)
                                          → 스피커 (ALSA dsnoop, mic 와 공유)
```

- **경계 원칙**: `perception` 은 프레임을 만지지 않음(박스 좌표만). `control` 은
  policy 만 결정하고 액추에이터 호출은 얇게. `recorder` 는 저장만.
- **장애 격리**: 추론 SEGV 가 레이저 ON 을 유지한 채 멈추는 시나리오는 Mega 의
  자율 keepalive watchdog (2 s) 로 차단.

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

---

## 저장소 안내

### 구조 (원 저장소 기준)

```
apps/                 실행 프로세스 (capture / inference / perception / audio /
                                    control / recorder / api / fusion)
packages/             공유 라이브러리 (bd_messages / bd_storage / bd_telemetry ...)
firmware/mega-stepper Arduino Mega 펌웨어 (PlatformIO, C++17)
infra/jetson/         compose, systemd, network fallback, kiosk autostart
infra/training/       LS 라벨 pull + YOLO/YAMNet 학습 + promote gate
data/ontology/        종 ontology yaml (single source of truth)
docs/                 설계·회고·시연 준비 문서
```

### 이 저장소에 포함된 것

- 이 `README.md` — 프로젝트 정체성 + 시스템 개요
- `blog-post.md` — 3 개월 개발 회고 (아키텍처·회귀·시연)
- `docs/architecture.md` — 8-프로세스 파이프라인 · ZMQ 토폴로지 · Docker + systemd · SQLite 스키마 진화
- `docs/perception.md` — YOLOv11n + TRT FP32 · label_map 진화 (r1 → r4) · safe_bird 오탐 회귀 서사
- `docs/audio.md` — YAMNet base + head · AudioBridge 4-gate · 회귀 5종 · 3-layer debug 인프라
- `docs/control.md` — PTZ Pelco-D · Laser CW / Blink · Manual override · Cooldown / Keepalive
- `docs/network.md` — LAN → Wi-Fi → AP fallback · NM dispatcher · veth 오판 회고
- `docs/datasets.md` — 7-class vision + 12-class audio · 라벨링 정책 · 재학습 자동화
- `firmware/README.md` — Mega D8 CMD_SET_LASER 프로토콜 · Keepalive watchdog · Emergency 상태

### 이 저장소에 포함되지 않은 것

- 실 모델 가중치 (`*.pt`, `*.engine`, `*.onnx`)
- 라벨링 데이터 (LS 원본 이미지·오디오)
- 자격증명 (환경변수 값, 인증서, tunnel token, AP password 등)
- 대상 지역/파트너/개인 식별 정보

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
Bird Detect — 엣지 AI 조류 방제 시스템 (showcase snapshot, v1.0-blog, 2026-07).
개인 상생 프로젝트, 협력 라벨링 팀 지원.
```

블로그 포스트 전문은 [`blog-post.md`](./blog-post.md) 를 참조하세요.
