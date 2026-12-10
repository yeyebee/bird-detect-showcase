# Bird Detect — 엣지 AI 조류 방제 시스템

Jetson Orin Nano Super 한 대가 카메라와 마이크로 유해조류(까치·까마귀·비둘기·참새·직박구리)를
찾아 추적하고, PTS-308 팬·틸트로 겨눈 520 nm 800 mW 레이저와 스피커의 천적 울음으로 쫓는다.
영상은 YOLOv11n(TensorRT), 울음은 YAMNet 이 본다. 탐지부터 발사까지 엣지에서 끝나고,
운영자는 태블릿의 웹 대시보드로 지켜보고 조작한다. 지역 농가의 조류 피해를 줄여 보려고
개인 시간에 만든 상생 프로젝트이고, 라벨링은 협력 라벨링 팀이, 제어보드는 협력 하드웨어
팀이 함께했다.

[부품 구성](docs/hardware.md) · [AI 모델](docs/models.md) · [아키텍처](docs/architecture.md) · [시험 결과](docs/results.md) · [대시보드](docs/dashboard.md) · [구성·동작 카드](docs/card.html) (HTML 파일을 내려받아 브라우저에서 실행) · [제작 기록](docs/blog-post.md)

[![대시보드 시연 화면](docs/img/dashboard-demo.png)](docs/dashboard.md)

*운영자 대시보드의 시연 뷰. 빨간 박스가 유해조류다. 스트림 칸에는 현장 녹화 프레임을 넣어 찍었다.*

> 이 저장소는 비공개 개발 저장소의 **문서 스냅샷**이다. 부품 구성, 모델 사양, 아키텍처와
> 알고리즘, 측정값, 문서 안의 코드 발췌를 싣는다. 소스 전체는 싣지 않는다.

## 무엇으로 만들었나

| 구분 | 부품 | 모델 · 규격 |
|---|---|---|
| 연산 | 엣지 컴퓨터 | NVIDIA Jetson Orin Nano Super 8 GB, JetPack 6, 25 W 모드 |
| 영상 | 카메라 | USB UVC 카메라, 운영 캡처 1280×720 @ 5 fps |
| 영상 | 렌즈 구동 | 28BYJ-48 스텝모터 ×2 + ULN2003 ×2 (줌 링, 포커스 링), 끝단 스위치 ×4 |
| 제어 | 제어보드 | ESP32-S3 (16 MB flash, 8 MB PSRAM), CH343 USB-UART |
| 조준 | 팬·틸트 | PTS-308, RS-485 Pelco-D 9600 bps |
| 방제 | 레이저 | 520 nm 녹색 800 mW, 정전류 드라이버, PWM 1 kHz 8-bit |
| 방제 | 스피커 | 액티브 스피커, 종별 천적음 재생 |
| 음향 | 마이크 | USB 오디오 어댑터(GeneralPlus), 모노 16 kHz |
| 통신 | 네트워크 | 이더넷 → Wi-Fi → AP 모드 자동 전환 |

부품별 사양과 인터페이스는 [docs/hardware.md](docs/hardware.md).

| | 비전 모델 | 음향 모델 |
|---|---|---|
| 모델 | YOLOv11n, 7 클래스 | YAMNet 임베딩 + Dense head, 12 클래스 |
| 추론 | TensorRT FP32, 입력 1280, GPU | TFLite + ONNX Runtime, CPU |
| 지연 | p50 67 ms, p95 82 ms | 1 초 단위 분류 |

학습 설정과 추론 경로는 [docs/models.md](docs/models.md).

## 결과

2026-11-26, 조류 영상 10 개를 프로젝터와 앰프로 재생해 카메라·마이크에 실제 입력으로
넣은 통합 시험의 기록이다. 레이저는 출력 0 으로 묶어 명령 경로를 쟀다.

| 지표 | 결과 | 세는 단위 |
|---|---|---|
| 영상 탐지 정밀도 | 93.8% (정탐 1,031 / 오탐 68) | 프레임의 박스 하나, 종까지 맞아야 정탐 |
| 울음 종 분류 정확도 | 97.8% (45 / 46) | 마이크의 유효 분류 한 건 |
| 탐지 → 레이저 명령 | 평균 426 ms, 최대 598 ms | 첫 탐지 프레임 → 제어보드 응답 |
| 울음 분류 → 천적음 | 평균 14 ms | 분류 이벤트 → 재생 시작 |
| 2 초 이내 반응 | 레이저 8/8, 천적음 8/8 | 유해조류 차시 |
| 비유해조류 차시의 오발동 | 0 건 | 2 차시 |

표의 원본 화면과 종별 분해는 [docs/results.md](docs/results.md).

## 동작

```mermaid
flowchart LR
  CAM([USB 카메라]) --> CAP[bd-capture]
  CAP <-->|gRPC| INF[bd-inference<br/>YOLOv11n · TensorRT]
  CAP -->|박스 원본| PER[bd-perception<br/>추적 · 종 다수결 · 표적]
  PER -->|표적| CTL[bd-control<br/>정책 · AF]
  CTL -->|hwlink 프레임| MCU[ESP32-S3 제어보드]
  MCU --> LAS([레이저])
  MCU --> STP([줌·포커스 모터])
  MCU -->|RS-485| PTZ([PTS-308 팬·틸트])
  MIC([USB 마이크]) --> AUD[bd-audio<br/>YAMNet]
  AUD -->|울음 분류| API[bd-api<br/>대시보드 · 천적음]
  PER -->|탐지| API
  PER -->|탐지| REC[bd-recorder<br/>클립 · 연속 녹화 · SQLite]
  CTL -->|명령 로그| REC
  API --> SPK([스피커])
```

| 단계 | 하는 일 | 숫자 |
|---|---|---|
| 캡처 | USB 카메라 프레임을 공유 메모리 링에 올린다 | 1280×720, 5 fps, 프레임당 약 2.8 MB, 8 슬롯 |
| 추론 | YOLOv11n TensorRT 엔진 (FP32) | 입력 1280, p50 67 ms |
| 추적·판정 | IoU 트래커, 종 다수결, threat score 로 표적 하나 선정 | 3 프레임 이어지면 확정 |
| 제어 | 조준 오차를 팬·틸트 속도로, 레이저 on, 1 초마다 keepalive | 명령 왕복 약 2 ms |
| 음향 | 1 초 단위로 울음 분류 | 12 클래스 |
| 천적음 | 탐지된 종의 천적 울음 재생 | 종별 쿨다운 (기본 30 초) |
| 기록 | 탐지·명령·음향 이벤트를 SQLite 에, 영상은 mp4 로 | 7 일 / 80 GB 롤링 |

프레임은 POSIX 공유 메모리로, 이벤트는 ZeroMQ pub/sub 로, 추론 요청은 gRPC 로 오간다.
프로세스마다 컨테이너 하나이고 Docker Compose 가 묶는다. 부팅 기동은 systemd 가 맡는다.

이 흐름을 버튼으로 돌려 볼 수 있는 모형이 [docs/card.html](docs/card.html) 이다.

[![구성·동작 카드의 시뮬레이터](docs/card-sim.png)](docs/card.html)

![현장 녹화본을 입력 1280 엔진으로 다시 추론한 장면](docs/img/detect-magpie.gif)

*현장 연속 녹화본(1280×720, 5 fps)을 r4 가중치의 입력 1280 엔진으로 다시 추론한 6 초(31 프레임)다.
28×30 px 안팎의 까치를 10 프레임에서 신뢰도 0.5 이상으로 잡았다. 굵은 박스가 0.5 이상,
가는 박스가 그 아래다. 화질이 나은 것은 [mp4](docs/img/detect-magpie.mp4).*

## 설계의 핵심

| 항목 | 내용 | 수치 · 근거 |
|---|---|---|
| 엣지 단독 처리 | 탐지, 판단, 발사가 Jetson 한 대 안에서 끝난다. 외부 서버에 의존하지 않는다 | 탐지 → 레이저 명령 평균 426 ms |
| 작은 표적 | 추론 입력을 1280 으로 올려 프레임을 축소하지 않는다 | 28×30 px 의 새를 탐지, p50 67 ms |
| 오발동 억제 | 3 프레임 연속 확정, 종 다수결, 표적 전환 히스테리시스 | 비유해조류 차시 오발동 0 건 |
| 공유 메모리 프레임 경로 | 캡처가 공유 메모리 링에 쓰고 추론·녹화가 슬롯 참조로 읽는다 | 프레임당 약 2.8 MB 가 메시지로 오가지 않는다 |
| 계약으로 묶인 프로세스 | 이벤트는 msgpack 으로 직렬화하고 스키마로 검증한다. 모르는 필드는 거부한다 | 컨테이너 7 개, 운영 토픽 10 개 |
| 호스트와 분리된 안전 차단 | 끄는 판단은 제어보드가 스스로 한다 | 레이저 2 초, 팬·틸트 20 초, 전체 30 초 워치독 |
| 엔코더 없는 오토포커스 | 끝단 스위치 기준의 하프스텝 좌표, 한 방향 접근 | 초점 폭 100 스텝 미만의 피크를 10 스텝 보폭으로 도착 |
| 종별 음향 방제 | 울음을 종으로 분류해 그 종의 천적음을 낸다. 자기 소리는 차단한다 | 분류 → 재생 평균 14 ms |
| 자동 복구 | 네트워크 3 단 전환, USB 재연결 복구, 컨테이너 재시작 정책 | 상위망이 없으면 AP 를 열어 대시보드 접속을 유지한다 |
| 시험 자동화 | 대시보드 버튼으로 10 차시 통합 시험을 진행한다. 판정과 집계는 서버가 하고 표와 CSV 로 낸다 | 차시마다 버튼 하나 |
| 장치 없는 검증 | 직렬 포트·레이저·카메라를 대역으로 바꿔 프로세스를 이어 붙여 시험한다 | 테스트 함수 511 개, 535 건 |

## 소프트웨어 스택

| 레이어 | 선택 | 근거 |
|---|---|---|
| 비전 추론 | YOLOv11n → ONNX → TensorRT **FP32** | 클래스 5 개 이상에서 신뢰도 채널의 정밀도를 보존한다 |
| 음향 추론 | YAMNet 임베딩 + Dense head (ONNX) | 사전학습 임베딩은 고정하고 작은 head 만 학습한다 |
| 트래커 | IoU 기반 트랙 + 종 다수결 | 한 프레임의 종 판정이 방제 판단을 흔들지 않는다 |
| 제어보드 펌웨어 | ESP32-S3, arduino-esp32, PlatformIO | 스텝 펄스, 끝단 검사, 워치독을 호스트와 분리한다 |
| 프로세스 간 통신 | 공유 메모리 + ZeroMQ + gRPC | 프레임은 공유 메모리로, 이벤트는 방송, 추론은 요청-응답 |
| 웹 | FastAPI + WebSocket + MJPEG, HTML 한 파일 | 엣지에서 빌드 단계 없이 배포한다 |
| 저장 | SQLite WAL, ffmpeg libx264 | 파일 하나로 옮길 수 있는 기록 |
| 배포 | Docker Compose + systemd | 프로세스 격리, 부팅 자동 기동 |

## 문서

| 문서 | 내용 |
|---|---|
| [docs/hardware.md](docs/hardware.md) | 부품 구성 — 모델과 규격, 부품별 사양, 인터페이스 |
| [docs/models.md](docs/models.md) | AI 모델 — YOLOv11n 과 YAMNet head 의 사양, 추론 경로, 성능 |
| [docs/architecture.md](docs/architecture.md) | 시스템 아키텍처 — 프로세스 분할, 데이터 평면, 실시간 예산 |
| [docs/messages.md](docs/messages.md) | 프로세스 간 인터페이스 — 토픽과 포트, 필드 표, gRPC, 공유 메모리 링 |
| [docs/perception.md](docs/perception.md) | 비전 인식 — 추론, 트래커, 표적 선정 알고리즘 |
| [docs/audio.md](docs/audio.md) | 음향 — 분류 파이프라인과 천적음 재생 gate |
| [docs/control.md](docs/control.md) | 제어 — 조준 루프, 팬·틸트, 레이저 |
| [docs/autofocus.md](docs/autofocus.md) | 오토포커스 — 선명도 지표와 탐색 알고리즘 |
| [firmware/esp32s3-ctrl.md](firmware/esp32s3-ctrl.md) | 제어보드 펌웨어 — 프레임 규약, 모터·레이저·중계, 워치독 |
| [docs/recorder.md](docs/recorder.md) | 기록 — 이벤트 적재, 클립, 연속 녹화, 보존 |
| [docs/dashboard.md](docs/dashboard.md) | 운영 대시보드 — 화면, 동기화 스트림, API |
| [docs/network.md](docs/network.md) | 네트워크 — 이더넷 → Wi-Fi → AP 전환 |
| [docs/operations.md](docs/operations.md) | 배포와 운영 — 이미지, 모델·펌웨어 교체, 자동 복구, 백업 |
| [docs/datasets.md](docs/datasets.md) | 데이터 — 클래스 체계, 라벨링, 재학습 |
| [docs/evaluation.md](docs/evaluation.md) | 평가 — 녹화본 평가 도구와 통합 시험 자동화 |
| [docs/results.md](docs/results.md) | 2026-11-26 통합 시험 결과 |
| [docs/testing.md](docs/testing.md) | 테스트 전략 — 장치 대역, 프로세스 연결 테스트, 불변식 |
| [docs/card.html](docs/card.html) | 구성·동작 카드 — 동작 시뮬레이터, 신호 흐름, 타이밍 상수 |
| [docs/blog-post.md](docs/blog-post.md) | 제작 기록 — 무엇으로 어떻게 만들었나 |
| [firmware/README.md](firmware/README.md) | 이전 세대(Arduino Mega) 리그의 펌웨어 |

## 원 저장소의 모습

```
apps/                 실행 프로세스 — capture / inference / perception / audio /
                      control / recorder / api / fusion / supervisor
packages/             공유 라이브러리 — hwlink (보드 프레임) / messages / storage /
                      shmframe / telemetry / modelreg / proto
firmware/esp32s3-ctrl 제어보드 펌웨어 (PlatformIO) — 운영
firmware/mega-stepper Arduino Mega 펌웨어 — 이전 세대 리그
tools/eval/           녹화본 평가 도구 (박스 영상 · 검토 시트 · 지연 집계)
tools/field/          현장 재생 시험 도구
infra/jetson/         compose, systemd, 네트워크 전환, udev
infra/training/       라벨 export → 학습 → promote gate
data/ontology/        종 ontology (비전·음향 공통)
```

| 항목 | 규모 |
|---|---|
| 기간 | 2026-05-22 ~ 2026-11-26, 커밋 335 개 |
| Python | 약 2.3 만 줄 + 테스트 약 1.1 만 줄 (테스트 함수 511 개) |
| 펌웨어 (C++) | ESP32-S3 약 860 줄, Mega 약 980 줄 |
| 대시보드 | HTML 한 파일 약 3,500 줄, API 라우트 90 여 개 |
| 도구 | 평가·현장 스크립트 약 4,300 줄 |

## 측정 조건과 범위

- 결과 표는 프로젝터와 앰프로 재생한 통합 시험의 값이다. 야외 현장의 재현율은 이 표의
  대상이 아니다.
- 레이저는 눈에 위험한 출력이다. 이 문서는 설치와 운용의 안전 기준을 대신하지 않는다.

## 이 저장소에 없는 것

- 소스 코드 전체, 모델 가중치, 라벨링 데이터, 시험용 영상·음원
- 자격증명과 접속 정보
- 대상 지역·파트너·개인 식별 정보
- 제어보드의 회로와 핀맵

## 태그

| 태그 | 시점 | 내용 |
|---|---|---|
| `v1.4-blog` | 2026-12 | 부품·모델 문서 추가, 전 문서를 설계 문서로 재작성 |
| `v1.3-blog` | 2026-12 | 메시지·테스트·운영 문서 추가, 탐지 클립 |
| `v1.2-blog` | 2026-12 | 시험 결과·대시보드·제작 기록·동작 카드 추가, 그림과 코드 발췌 |
| `v1.1-blog` | 2026-11 | 제어보드 교체, 입력 1280, r6, 연속 녹화, AF, 평가 방법 |
| `v1.0-blog` | 2026-07 | 첫 스냅샷 |

## 라이선스

MIT License. `LICENSE` 파일 참조.

```
Bird Detect — 엣지 AI 조류 방제 시스템 (showcase snapshot, v1.4-blog, 2026-12).
개인 상생 프로젝트. 협력 라벨링 팀·협력 하드웨어 팀 지원.
```
