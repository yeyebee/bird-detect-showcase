# Bird Detect — 엣지 AI 조류 방제 시스템

Jetson Orin Nano 한 대가 카메라와 마이크로 유해조류(까치·까마귀·비둘기·참새·직박구리)를
찾아 추적하고, 팬·틸트 짐벌로 겨눈 800 mW 녹색 레이저와 스피커의 천적 울음으로 쫓는다.
탐지부터 발사까지 엣지에서 끝나고, 운영자는 태블릿의 웹 대시보드로 지켜보고 조작한다.
지역 농가의 조류 피해를 줄여 보려고 개인 시간에 만든 상생 프로젝트이고, 라벨링은
협력 라벨링 팀이, 제어보드는 협력 하드웨어 팀이 함께했다.

[제작 기록](docs/blog-post.md) · [구성·동작 카드](docs/card.html) (HTML 파일을 내려받아 브라우저에서 실행) · [시험 결과](docs/results.md) · [대시보드 둘러보기](docs/dashboard.md) · [v1.1 변경 요약](docs/changes-v1.1.md)

[![대시보드 시연 화면](docs/img/dashboard-demo.png)](docs/dashboard.md)

*운영자 대시보드의 시연 뷰. 빨간 박스가 유해조류다. 스트림 칸에는 현장 녹화 프레임을 넣어 찍었다.*

> 이 저장소는 비공개 개발 저장소의 **문서 스냅샷**이다. 클론해서 돌리는 코드는 없고,
> 설계 결정·측정값·실패 기록과 문서 안의 코드 발췌가 전부다. 원 저장소에는 현장 접속
> 정보와 협력 팀의 자료가 이력에 섞여 있어 통째로 공개하지 않는다.

## 결과

2026-11-26, 조류 영상 10 개를 프로젝터와 앰프로 재생해 카메라·마이크에 실제 입력으로
넣은 통합 시험의 기록이다. 레이저는 출력 0 으로 묶어 명령 경로만 쟀다.

| 지표 | 결과 | 세는 단위 |
|---|---|---|
| 영상 탐지 정밀도 | 93.8% (정탐 1,031 / 오탐 68) | 프레임의 박스 하나, 종까지 맞아야 정탐 |
| 울음 종 분류 정확도 | 97.8% (45 / 46) | 마이크의 유효 분류 한 건 |
| 탐지 → 레이저 명령 | 평균 426 ms, 최대 598 ms | 첫 탐지 프레임 → 제어보드 응답 |
| 울음 분류 → 천적음 | 평균 14 ms | 분류 이벤트 → 재생 시작 |
| 2 초 이내 반응 | 레이저 8/8, 천적음 8/8 | 유해조류 차시 |
| 비유해조류 차시의 오발동 | 0 건 | 2 차시 |

표의 원본 화면, 종별 분해, 이 숫자가 말하지 않는 것은 [docs/results.md](docs/results.md).

## 동작

![현장 녹화본을 입력 1280 엔진으로 다시 추론한 장면](docs/img/detect-magpie.gif)

*현장 연속 녹화본(1280×720, 5 fps)을 입력 1280 엔진으로 다시 추론해 박스를 얹었다.
실시간 화면이 아니다. 굵은 박스는 신뢰도 0.5 이상, 가는 박스는 그 아래다. 6 초 31 프레임
가운데 10 프레임을 0.5 이상으로 잡았다. 까치가 28×30 px 안팎이라 매 프레임 잡지는 못한다.
당시 운영 엔진(입력 640)은 이 까치를 한 번도 잡지 못했고, 방제는 나가지 않았다. 까치는
스스로 날아갔다. 화질이 나은 것은 [mp4](docs/img/detect-magpie.mp4).*

| 단계 | 하는 일 | 숫자 |
|---|---|---|
| 캡처 | USB 카메라 프레임을 공유 메모리에 올린다 | 1280×720, 5 fps |
| 추론 | YOLOv11n TensorRT 엔진 (FP32) | 입력 1280, p50 67 ms |
| 추적·판정 | 트랙 유지, 종 다수결, 표적 하나 선정 | 3 프레임 이어지면 확정 |
| 제어 | 짐벌 조준, 레이저 on, 1 초마다 keepalive | 명령 왕복 약 2 ms |
| 음향 | 1 초 단위로 울음 분류 (YAMNet 임베딩 + 학습한 head) | 12 클래스 |
| 천적음 | 탐지된 종의 천적 울음 재생 | 종별 쿨다운 (기본 30 초) |
| 기록 | 탐지·명령·음향 이벤트를 SQLite 에, 영상은 mp4 로 | 7 일 / 80 GB 롤링 |

호스트가 멈춰도 장치가 켜진 채 남지 않게, 끄는 판단은 제어보드가 스스로 한다.

| 대상 | 조건 | 제어보드가 하는 일 |
|---|---|---|
| 레이저 | on 명령이 2 초 동안 다시 오지 않음 | 레이저만 끈다 |
| 짐벌 | 이동 명령 뒤 20 초 동안 새 명령 없음 | 정지 프레임을 스스로 보낸다 |
| 전체 | 유효한 명령이 30 초 동안 없음 | 비상: 모터 정지, 레이저 OFF, 짐벌 정지 |

이 흐름을 버튼으로 돌려 볼 수 있는 모형이 [docs/card.html](docs/card.html) 이다.

[![구성·동작 카드의 시뮬레이터](docs/card-sim.png)](docs/card.html)

## 구성

### 하드웨어

| 부품 | 내용 |
|---|---|
| 컴퓨터 | Jetson Orin Nano Super 8 GB (JetPack 6.x) |
| 카메라 | USB 3.0, 줌·포커스 링을 스텝모터로 구동 |
| 마이크 | USB, 16 kHz mono |
| 제어보드 | ESP32-S3 (USB 시리얼) — 스텝모터 2 축, 끝단 스위치 4 개, 레이저 PWM, RS-485 |
| 짐벌 | RS-485 Pelco-D, 제어보드가 프레임을 중계 |
| 레이저 | 800 mW 녹색, 정전류 드라이버, PWM 디밍 |
| 스피커 | 액티브 스피커 (ALSA) |
| 네트워크 | 이더넷 → Wi-Fi → AP 모드 순으로 fallback |

회로와 핀맵은 보드를 설계한 쪽의 자료라 싣지 않는다.

### 파이프라인

```mermaid
flowchart LR
  CAM([USB 카메라]) --> CAP[bd-capture]
  CAP <-->|gRPC| INF[bd-inference<br/>YOLOv11n · TensorRT]
  CAP -->|박스 원본| PER[bd-perception<br/>추적 · 종 다수결 · 표적]
  PER -->|표적| CTL[bd-control<br/>정책 · AF]
  CTL -->|hwlink 프레임| MCU[ESP32-S3 제어보드]
  MCU --> LAS([레이저])
  MCU --> STP([줌·포커스 모터])
  MCU -->|RS-485| PTZ([팬·틸트 짐벌])
  MIC([USB 마이크]) --> AUD[bd-audio<br/>YAMNet]
  AUD -->|울음 분류| API[bd-api<br/>대시보드 · 천적음]
  PER -->|탐지| API
  PER -->|탐지| REC[bd-recorder<br/>클립 · 연속 녹화 · SQLite]
  CTL -->|명령 로그| REC
  API --> SPK([스피커])
```

프레임은 POSIX 공유 메모리로, 이벤트는 ZMQ pub/sub 로, 추론 요청만 gRPC 로 오간다.
프로세스마다 컨테이너 하나이고 Docker Compose 가 묶는다. 부팅 기동은 systemd 가 맡는다.

### 소프트웨어

| 레이어 | 선택 | 이유 |
|---|---|---|
| 비전 추론 | YOLOv11n → ONNX → TensorRT **FP32** | 5 종 이상에서 FP16 엔진은 신뢰도 채널이 무너졌다 |
| 음향 추론 | YAMNet 임베딩 + Dense head (ONNX) | 사전학습 임베딩은 고정, 작은 head 만 학습 |
| 트래커 | IoU 기반 트랙 + 종 다수결 | 한 프레임의 종 오판이 방제 판단을 흔들지 않게 |
| 제어보드 펌웨어 | ESP32-S3, PlatformIO | 스텝 펄스·끝단 검사·워치독을 호스트와 분리 |
| 프로세스 간 통신 | 공유 메모리 + ZMQ + gRPC | 큰 데이터는 복사 없이, 이벤트는 방송, 추론은 요청-응답 |
| 웹 | FastAPI + WebSocket + MJPEG, HTML 한 파일 | 엣지에서 빌드 단계 없이 |
| 저장 | SQLite WAL, ffmpeg libx264 | 파일 하나로 옮길 수 있는 기록 |
| 배포 | Docker Compose + systemd | 프로세스 격리, 부팅 자동 기동 |

## 문서

처음이라면 [제작 기록](docs/blog-post.md) 하나만 읽어도 된다.

| 문서 | 내용 |
|---|---|
| [docs/blog-post.md](docs/blog-post.md) | 제작 기록 — 결과, 그리고 틀렸던 것들 |
| [docs/results.md](docs/results.md) | 2026-11-26 통합 시험 결과와 읽는 법 |
| [docs/dashboard.md](docs/dashboard.md) | 대시보드 화면, 동기화 스트림, API 묶음 |
| [docs/card.html](docs/card.html) | 구성·동작 카드 — 동작 시뮬레이터, 신호 흐름, 타이밍 상수 |
| [docs/architecture.md](docs/architecture.md) | 8 프로세스 파이프라인, ZMQ 토폴로지, 스키마 |
| [docs/messages.md](docs/messages.md) | 프로세스 사이 메시지 — 토픽과 포트, 필드 표, 시계 둘, gRPC, 공유 메모리 |
| [docs/testing.md](docs/testing.md) | 장치 없이 확인하는 범위, 현장 회귀를 막는 테스트, 테스트가 못 보는 것 |
| [docs/operations.md](docs/operations.md) | 배포, 모델·펌웨어 교체, 장치 재연결, 생존 감시, 백업 |
| [docs/perception.md](docs/perception.md) | 모델 이력 r1 → r6, FP32 고정, 입력 1280, 트래커와 표적 선정 |
| [docs/audio.md](docs/audio.md) | YAMNet head, 천적음 재생 gate, 회귀 8 건 |
| [docs/control.md](docs/control.md) | 짐벌·레이저 제어, blink 모드, keepalive |
| [docs/autofocus.md](docs/autofocus.md) | 초점 곡선 실측, 한 방향 접근, 도착 판정 |
| [docs/recorder.md](docs/recorder.md) | 연속 녹화, 보존, PC 이관 |
| [docs/evaluation.md](docs/evaluation.md) | 평가 도구와 통합 시험의 절차·판정 규칙 |
| [docs/network.md](docs/network.md) | LAN → Wi-Fi → AP fallback, Wi-Fi 패널 |
| [docs/datasets.md](docs/datasets.md) | 비전 7 종 / 음향 12 종 라벨링과 재학습 |
| [firmware/esp32s3-ctrl.md](firmware/esp32s3-ctrl.md) | 제어보드 펌웨어, 프레임 규약, 보드 교체 회고 |
| [firmware/README.md](firmware/README.md) | v1.0 의 Arduino Mega 리그 펌웨어 |
| [docs/changes-v1.1.md](docs/changes-v1.1.md) | 2026-09~11 변경 한 장 요약, 회귀 15 건 |
| [docs/retrospective-2026-07.md](docs/retrospective-2026-07.md) | 첫 석 달의 긴 회고 (2026-07, 13 장은 2026-11 추가) |

## 원 저장소의 모습

```
apps/                 실행 프로세스 — capture / inference / perception / audio /
                      control / recorder / api / fusion / supervisor
packages/             공유 라이브러리 — hwlink (보드 프레임) / messages / storage /
                      shmframe / telemetry / modelreg / proto
firmware/esp32s3-ctrl 제어보드 펌웨어 (PlatformIO) — 운영
firmware/mega-stepper Arduino Mega 펌웨어 — v1.0 리그
tools/eval/           녹화본 평가 도구 (박스 영상 · 검토 시트 · 지연 집계)
tools/field/          현장 재생 시험 도구
infra/jetson/         compose, systemd, 네트워크 fallback, udev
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

## 한계

- 시험 숫자는 프로젝터 화면을 다시 찍은 재생 시험의 것이다. 실제 논에서의 재현율과,
  레이저를 본 새가 실제로 떠나는지는 아직 재지 못했다.
- 비둘기의 종 단위 정밀도는 71.9% 다. 멀리 있는 작은 새는 유해 여부는 잡아도 종이 섞인다.
- 비유해조류는 한 클래스다. 세분 라벨링 뒤 재학습이 남았다.
- 가려졌다 다시 나온 새는 새 트랙이 된다. 마리 수와 방제 횟수가 실제보다 많게 나온다.
- 레이저 최대 출력 뒤 몇 분 안에 엣지 보드가 리셋된 일이 몇 번 있었다. 낮은 출력의
  반복 시험에서는 재현되지 않았고 원인을 확정하지 못했다.
- 자동 초점은 한 번에 38~39 초가 걸리고, 줌을 바꾸면 다시 돌려야 한다.
- 테스트는 사람이 돌릴 때만 돈다. CI 가 없다 ([docs/testing.md](docs/testing.md) 6 절).
- 레이저는 눈에 위험한 출력이다. 이 문서는 설치·운용 안전 기준을 대신하지 않는다.

## 이 저장소에 없는 것

- 소스 코드 전체, 모델 가중치, 라벨링 데이터, 시험용 영상·음원
- 자격증명과 접속 정보 (환경변수 값, 터널, AP 암호)
- 대상 지역·파트너·개인 식별 정보
- 제어보드의 회로와 핀맵

## 태그

| 태그 | 시점 | 내용 |
|---|---|---|
| `v1.3-blog` | 2026-12 | 메시지·테스트·운영 문서 추가, 옛 문서 문체 통일과 사실 정정, 탐지 클립 |
| `v1.2-blog` | 2026-12 | 시험 결과·대시보드·제작 기록·동작 카드 추가, 그림과 코드 발췌 |
| `v1.1-blog` | 2026-11 | 제어보드 교체, 입력 1280, r6, 연속 녹화, AF, 평가 방법 |
| `v1.0-blog` | 2026-07 | 첫 회고 시점의 스냅샷 |

## 라이선스

MIT License. `LICENSE` 파일 참조.

```
Bird Detect — 엣지 AI 조류 방제 시스템 (showcase snapshot, v1.3-blog, 2026-12).
개인 상생 프로젝트. 협력 라벨링 팀·협력 하드웨어 팀 지원.
```
