---
title: "Jetson Orin Nano 위에 실시간 조류 방제 시스템을 만들며"
description: "실시간 감지·추적·방제까지 3개월간 만든 엣지 AI 시스템의 아키텍처·회귀·회고"
pubDate: 2026-07-24
tags: ["edge-ai", "jetson", "yolo", "tensorrt", "docker", "arduino", "ptz", "yamnet"]
draft: false
---

## 0. 이 글에 대하여

한 번에 하나씩 만들어보고 싶었던 것들이 있었다.

- 엣지 디바이스(Jetson Orin Nano) 위에서 **여러 프로세스가 서로 다른 언어·트랜스포트로**
  협업하는 실시간 파이프라인
- 모델을 **PyTorch → ONNX → TensorRT** 로 실제 배포하는 CI/gate 흐름
- **하드 리얼타임(마이크로초 STEP 펄스)** 요구를 별도 MCU 로 분리하는 시스템 경계
- 인터넷이 오락가락하는 **현장 환경 (LAN 뽑힘, Wi-Fi 끊김, AP fallback)** 에도 UI 가
  살아있는 인프라
- **정량 로그** 로 KOLAS 급 심사에 낼 수 있는 이벤트 트리거 클립 저장

이 프로젝트(Bird Detect)는 그 다섯을 한꺼번에 겪을 수 있는 자리였다. 개인 상생
프로젝트로 시작해 3 개월 동안 233 커밋을 쌓았고, 카메라·마이크로 유해조류를 감지해서
PTZ 로 조준하고 800 mW 녹색 레이저 + 스피커로 방제한다.

이 글은 완성 자랑이 아니라 **회고 기록**이다. 무엇을 결정했는지, 어디서 회귀가 났는지,
어떻게 발견해서 어떻게 고쳤는지 남긴다. 익명화 정책에 따라 실제 지역·인원·자격증명·
IP 는 모두 마스킹했다.

### 목차

1. [왜 이 시스템인가 — 문제 정의](#1-왜-이-시스템인가--문제-정의)
2. [아키텍처 — 왜 8 프로세스 파이프라인인가](#2-아키텍처--왜-8-프로세스-파이프라인인가)
3. [Perception — YOLO 로 종을 분류하다](#3-perception--yolo-로-종을-분류하다)
4. [Audio — YAMNet 위에 얹은 head](#4-audio--yamnet-위에-얹은-head)
5. [Control — PTZ, 레이저, 그리고 방어적 policy](#5-control--ptz-레이저-그리고-방어적-policy)
6. [Firmware — Arduino Mega 는 왜 아직 살아있나](#6-firmware--arduino-mega-는-왜-아직-살아있나)
7. [Network — LAN → Wi-Fi → AP fallback](#7-network--lan--wi-fi--ap-fallback)
8. [데이터 파이프라인 — 라벨링에서 배포까지](#8-데이터-파이프라인--라벨링에서-배포까지)
9. [회귀 총집합 — 무엇이 어떻게 무너졌나](#9-회귀-총집합--무엇이-어떻게-무너졌나)
10. [운영·시연 — 원격, kiosk, 전시 뷰](#10-운영시연--원격-kiosk-전시-뷰)
11. [남은 과제](#11-남은-과제)
12. [회고 — 배운 것들](#12-회고--배운-것들)

부록: A. Latency 예산 / B. 저장소 안내 / C. 환경변수 스키마 / D. 다룬 것들 체크리스트

---

## 1. 왜 이 시스템인가 — 문제 정의

**감지에서 반응까지의 지연이 곧 성패다.** 새는 빠르고, 학습 능력이 있어서 자극이
지연되거나 반복되면 무감각해진다. 그래서:

- **감지 (Vision)**: 5 fps 이상, 종 분류 신뢰도 0.5+, 200 ms 이내 대응 가능해야 함.
- **감지 (Audio)**: 마이크 콜 → 종 판정 → 이벤트까지 1 초 이내.
- **반응**: PTZ 는 픽셀 오차 → pan/tilt 명령을 100 ms 안에, 레이저는 그다음 tick 에.
- **정량 근거**: 감지·명령·클립을 모두 wall-clock 정합으로 SQLite 에 남겨야 KOLAS
  심사가 통과됨.

그리고 무엇보다 **오탐 억제가 우선**이다. 양성종(보호종) 을 향해 레이저가 발동하면
시스템 존재 이유가 무너진다. 오탐 회귀를 얼마나 빨리 발견하고 얼마나 정확히 뿌리를
자르느냐가 이 프로젝트의 성패에 가까웠다.

---

## 2. 아키텍처 — 왜 8 프로세스 파이프라인인가

Legacy 는 Flask + threading 기반의 모놀리식 mini-PC 구현이었다. 새 스택은 **Jetson
Orin Nano 로 옮기면서 프로세스를 8 개로 쪼갰다.**

```
capture ─ inference ─ perception ─ control ─┐
   │          │           │            │    │
   │          │           │            │    ├─ recorder ─ SQLite
   │          │           └─ audio ────┘    │
   └─ frame.ready SHM ─────────────────► api (FastAPI + WSBridge + AudioBridge)
                                             │
                                             └─ /ws + MJPEG + REST + kiosk
```

### 왜 이렇게 나눴나

- **장애 격리**: 추론이 SEGV 로 죽어도 `control` 은 살아 있어 마지막 명령을 안전
  상태(PTZ stop + laser off) 로 되돌린다. 모놀리식이면 통째로 멈추면서 레이저 ON
  상태가 방치될 수 있다.
- **hot-swap**: 모델을 바꿀 때 `inference` 만 재시작한다. 카메라 재초기화·PTZ
  homing 없이 몇 초 안에 새 engine 로 바뀐다.
- **transport-agnostic 추론**: `inference` 는 gRPC 서버다. 로컬은 UDS + SHM,
  원격은 TCP + NVENC H.264. 같은 인터페이스라 외부 GPU 노드로 오프로딩할 때도
  코드 한 줄 안 바꾼다.
- **큰 데이터 / 작은 데이터 분리**: 프레임은 POSIX shared memory 로 zero-copy,
  이벤트(BBox·CommandLog·SoundEvent) 는 ZMQ msgpack. 두 채널의 latency 특성이
  다르니 강제로 하나로 묶으면 어느 한쪽이 손해 본다.

### Docker Compose + systemd oneshot

컴포즈 스택은 `birddetect.service` 라는 systemd oneshot 유닛으로 부팅 시 자동
기동된다. `/etc/birddetect.env` 를 `EnvironmentFile=-` 로 로드하고 `docker compose
up -d` 를 실행하는 얇은 wrapper. 이 경계 덕에 나중에 뼈아픈 회귀를 하나 방지했다.

> **회귀 방지 규칙 (내 memory 에도 박제)**: `bd-*` 재시작은 반드시 `systemctl
> restart birddetect` 로만. `docker compose` 를 직접 부르면 EnvironmentFile 이
> 누락돼 `BD_CAPTURE_SOURCE` 등이 default(dummy) 로 회귀해 카메라·PTZ 가 조용히
> 비활성화된다. 이런 회귀는 콘솔에서 조용히 넘어가서 나중에 시연장에서 폭발한다.

### 프로세스 · 포트 · 토픽 요약

| 프로세스 | 컨테이너 | 역할 | in | out |
|---|---|---|---|---|
| capture | bd-capture | v4l2 → SHM ring + gRPC stream | /dev/video0 | frame.ready (5559), gRPC → inference |
| inference | bd-inference | TRT engine | gRPC | Detection[] |
| perception | bd-perception | tracker + label_map + policy | 5556 | detection (5557), target |
| audio | bd-audio | YAMNet ONNX 분류 | /dev/snd | audio.event (5560) |
| control | bd-control | policy → PTZ + laser | 5557 + manual (5561) | command (5558) |
| recorder | bd-recorder | 이벤트 트리거 clip + DB | 여러 SUB | SQLite + mp4 |
| api | bd-api | FastAPI + WS + MJPEG + wifi | 여러 SUB + REST | 8080/tcp, PtzManualCommand (5561) |
| (내장) | bd-api 안 | AudioBridge + WSBridge + FrameSource + HeartbeatMonitor | | |

`AudioBridge` 만 별도 프로세스가 아니고 `bd-api` 안 daemon thread 다. 이유는 이
브릿지가 `audio_out._player` 뮤텍스를 공유해야 동시 재생 1 개 제약을 보장할 수 있고,
ontology hot-reload 도 같은 프로세스여야 안전하기 때문이다.

---

## 3. Perception — YOLO 로 종을 분류하다

### 3.1 모델 진화 — r1 → r2 → r3 → r4

Vision 모델은 4 번 재학습했다. 각 라운드가 무엇을 배웠는지가 곧 이 프로젝트의
데이터 회고다.

| 라운드 | 클래스 수 | 클래스 구성 | 무엇을 배웠나 |
|---|---|---|---|
| r1 (5-class) | 5 | crow / magpie / pigeon / sparrow / others | baseline. sparrow 저확률 오탐 시작 |
| r2 (7-class) | 7 | + bulbul + safe_bird | safe_bird 오탐 폭발 (crow 사진을 safe_bird 66~75%) |
| r3 (6-class) | 6 | safe_bird 라벨을 학습에서만 제외 (hard negative background) | 감지 성능 저조 → 롤백 |
| r4 (7-class, 200 epoch) | 7 | r2 데이터셋 + epoch ↑ | 실 배포. 오탐은 UI 색 통일 + track 다수결로 완화 |

정답 하나로 수렴하지 않았다. 다만 **매 라운드 무엇이 무너졌는지를 명확히 남기는 게
다음 라운드의 재료가 된다는 것**을 배웠다. 특히 `--exclude-labels safe_bird` 옵션으로
LS 데이터셋에서 특정 라벨의 박스를 drop 해 hard negative background 로 학습하는
`infra/training/pull_ls_vision.py` 의 옵션은 r3 의 유산이다 — r3 자체는 rollback
됐지만 이 옵션은 살아남았다.

### 3.2 label_map 은 코드에 박제

각 라운드의 학습 결과 클래스 인덱스를 도메인 라벨(harmful_bird / safe_bird) 로 매핑
하는 표는 `apps/perception/src/bd_perception/mapping.py` 에 상수로 박아뒀다.

```python
# 7-class r4 배포용 (실 운영)
SPECIES_7_LABEL_MAP: LabelMap = {
    0: "harmful_bird",  # crow
    1: "harmful_bird",  # magpie
    2: "harmful_bird",  # pigeon
    3: "harmful_bird",  # sparrow
    4: "harmful_bird",  # bulbul
    5: "harmful_bird",  # others
    6: "safe_bird",     # 방제 대상 아님
}
```

이걸 yaml 로 옮기지 않고 코드에 둔 이유는 **compose 의 `--label-map species7`
플래그로 CLI 선택**하기 위해서다. yaml 은 UI 표시용 (kr 한글명, color, predator
sound 매핑) 으로만 쓴다. 두 소스가 어긋나면 회귀 나기 쉬워서 memory 에 규칙을
박제했다:

> **compose 의 `perception` 서비스에는 `--ontology yaml` 을 넘기지 말 것.**
> perception 은 `mapping.py` 만 사용한다. yaml 을 넘기면 vision-r4 cls 6 (safe_bird)
> emit → label_map miss → emit skip 회귀.

### 3.3 회고: FP16 saturation — 왜 감지가 안 됐나

가장 뼈아팠던 회귀. 5-class r1 을 평소처럼 `--fp16` 으로 TRT engine 을 빌드했는데
**카메라 시야에 명확한 비둘기 사진을 두고도 `max_score: 0.012`** 였다. PyTorch 0.926,
ONNX 0.926, FP32 TRT 0.94 는 정상. FP16 만 부서졌다.

원인은 다중 class sigmoid 채널 (cls 0–4 각자 0~1) 이 FP16 dynamic range 안에서 서로
가까운 값들이 saturate·noise 로 뭉개진 것. 1-class baseline 은 채널 1 개라 문제
없었다.

디버그가 오래 걸린 이유가 더 아팠다. 처음엔 "사진이 시야에 없나"·"도메인 shift"·
"preprocessing 문제" 같은 추측에 매달렸다. **preview.jpg 를 다운로드해서 눈으로 한 번
보는 것**을 못 했다. 카메라 frame 을 실제로 뽑아 보고 1-class engine 으로 isolation
실험을 한 번에 하니 30 분 안에 root cause 가 잡혔다.

이제 memory 에 못을 박아뒀다:

> **feedback-trt-fp16-5class** — 5+ class YOLO TRT engine 은 FP32 필수.
> `BD_TRT_PRECISION=fp32 ./infra/scripts/build_trt_engine.sh ...` 로만 빌드.
> 새 모델 배포 전 항상 카메라 frame 으로 PT/ONNX/TRT max_score 비교.

**교훈**: 가정을 세우기 전에 **raw 데이터부터 눈으로 보라.**

### 3.4 tracker 안정화 — 다수결로 UI 안 흔들리게

`perception` 은 ByteTrack 기반 track_id 를 유지한다. 초기엔 track_id 유지되면서도
프레임마다 species 가 바뀌면 UI 라벨이 깜빡였다 (한 track 이 crow → magpie → crow
사이를 왔다갔다). 원인은 low-confidence 프레임에서 top-1 이 요동치는 것.

Fix: **track 수명 동안의 species 다수결을 tracker 내부에 두고**, `TargetEvent` 에는
그 다수결을 실었다. UI 카운터도 `track_id` 기준 dedup 해서 "10 프레임 = 10 마리" 로
집계되던 회귀를 없앴다. 한 마리는 track 하나, 그게 자연스러운 metric 이다.

---

## 4. Audio — YAMNet 위에 얹은 head

### 4.1 왜 YAMNet base + trained head 인가

바닥부터 학습할 데이터가 없었다. Google YAMNet (AudioSet 5 백만 클립 기반) 이 이미
1024-dim embedding 을 잘 뽑아낸다. 그래서 **base 는 freeze, head 만 fine-tune**:

```
raw PCM (16 kHz mono)
  │
  ▼
YAMNet base (TFLite, 43 MB)  ── freeze ──
  │
  ▼  1024-dim embedding (per 0.96 s frame)
  │
  ├─ timestep mean (segment 단위)
  │
  ▼
Dense(256, ReLU)              ── head 학습 ──
  │
  ▼
Dropout(0.3)
  │
  ▼
Softmax(N classes)
  │
  ▼  ONNX export (수백 KB)
```

학습 데이터는 협력 라벨링 팀이 LS Project 5 (Audio) 에서 시간 구간 라벨링. 종별 클립
300+ 목표, non-event (농기계·바람·비·사람 목소리·무음) 도 **각 300+** — 이게 부족하면
모델이 모든 소리를 새로 분류하려 들어 오탐이 폭증하기 때문이다.

### 4.2 AudioBridge — 4-gate 라우터

감지 → 소리 재생은 단순 매핑이 아니다. `bd-api` 안 `AudioBridge` (별도 daemon thread)
가 **4 개 gate** 를 통과한 이벤트만 실 재생한다:

1. `audio.playback_enabled` (KV) — 전체 스위치
2. `audio.harmful_response_enabled` (KV) — 유해 응답 스위치
3. **species_active 정책** — 종별 토글 (예: sparrow 는 저녁 시간 방제 안 함)
4. **species 별 쿨다운** (default 30 s) — spam 방지

여기까지 통과하면 ontology yaml 에서 종 → predator sound (`bird_alert_crow.mp3` 등)
lookup 후 재생. 재생 성공 시 `SoundEvent(class_name='predator_sound')` 를 PUB 해서
recorder 가 자동 clip 저장 + KOLAS 통계 반영.

### 4.3 회고: 시연장 스피커 재생음이 다시 감지되는 폐루프

리허설에서 튀어나온 사고. **AudioBridge 가 predator sound (까악까악) 를 재생하면
방금 재생한 그 소리를 마이크가 다시 잡아 crow 콜로 분류 → 또 재생 → 무한 폐루프.**
쿨다운 30 s 로 억제됐지만 30 초마다 시연장에서 스피커가 저절로 울렸다.

임시 방편:
- `threshold 0.5 → 0.7` 로 올려 저확률 재분류 억제 (참새 57% 등)
- `debounce_sec` 1 초 유지
- 별도 gate `audio.harmful_response_enabled` 를 UI 에서 토글 가능하게

근본 fix (미완):
- 재생 구간(재생 시작 ~ 종료+1s) 동안 마이크 판정 skip 하는 mute window
- 스피커 톤을 다르게 (원음 대신 실제 predator 발성 or 초음파)

이 회귀는 **audio·control 이 한 방에서 동거하는 시스템의 본질적 문제** 다. 다음
라운드에 mute window 도입 예정.

### 4.4 마이크 디버그 UI — 접촉 불량과의 싸움

시연장에서 마이크가 조용해지는 사고가 잦았다. USB 접촉 불량, ALSA default device
가 pulseaudio 부재로 `max_input_channels=0` 인 이상한 device 로 라우팅되던 회귀 등.

Debug UI 카드를 추가해 실시간 RMS/peak/top1 을 UI 헤더에 노출:

```
mic:  rms 0.021  peak 0.34  top1 = machinery (0.62)
```

이 카드 덕에 "마이크가 안 잡히나 봐요" 를 원격 UI 만 보고 초 단위로 판정할 수
있게 됐다. Probe 이벤트 (5 s 마다 threshold 미달 chunk 도 `confidence=0.0` 로
발행) 로 dashboard 를 실시간 갱신한다.

관련 인프라 fix:
- `infra/jetson/asound.conf` 로 ALSA default → `hw:0,0` (USB Audio Device) 고정
- Docker 컨테이너 `libasound2-plugins` 추가 (PortAudio profile 파싱 실패 회귀)
- `bd-audio` + `bd-api` 가 마이크를 동시 read 해야 UI probe 가 살아있어서 ALSA
  `dsnoop` 도입 (System V shm 공유 → `ipc: host` 필수)

이런 인프라 조각들이 하나씩 무너지면 audio 전체가 조용해진다. 각 회귀는 커밋 로그에
`fix(audio/docker): libasound2-plugins 추가 — PortAudio hw:0,0 profile 파싱 실패`
같은 형태로 박제됐다.

---

## 5. Control — PTZ, 레이저, 그리고 방어적 policy

### 5.1 PTZ 옵션 B — 시리얼 owner 는 한 명

PTZ (Pelco-D over RS-485) 는 시리얼 owner 가 한 명이어야 한다. bd-control 이
자동 추적을 하는데 bd-api 도 UI 버튼으로 수동 명령을 보내야 한다. 두 프로세스가
같은 `/dev/ttyTHS1` 을 열면 서로 명령이 섞여 카메라가 마비된다.

**옵션 B**: `bd-control` 만 시리얼을 열고, `bd-api` 는 `PtzManualCommand` 를 ZMQ 로
PUB 한다. bd-control 이 `--sub-manual tcp://api:5561` 로 SUB 해서 auto/manual KV
를 확인하고 중재한다. UI 가 manual 버튼을 누르면 `runtime_state.ptz_auto_mode`
가 `manual` 로 세팅되고 (TTL 5s), 그 시간엔 자동 추적을 멈춘다.

TTL 이 중요하다. 운영자가 UI 를 닫으면 5 초 후 자동 추적으로 복귀. 안 그러면
manual 로 굳어 자동 감지 이벤트에 무반응이 된다.

### 5.2 레이저 CW → blink

초기엔 감지 시 레이저를 CW (continuous wave) 로 켰다. **정적 광점은 새가 곧 무시
한다**는 관찰이 시연에서 나왔다. 그래서 blink 모드를 추가:

```python
# 예: 4초 · 10 Hz 로 자극. 실 KV default 는 200/200/5 (5회, 2초).
laser.blink(on_ms=100, off_ms=100, cycles=20)
```

- **안전 등급 무관**: IEC 60825-1 은 피크 출력 기준이라 CW 800 mW = blink 800 mW
  피크. 등급 동일.
- **off_ms 상한 1500 ms**: Mega keepalive 2 s 안에 반드시 다음 on 이 와야 firmware
  가 자율 off 하지 않는다. `bd_control/actuators/laser.py` 의 `_validate_blink` 가
  `BLINK_OFF_MS_MAX=1500` 을 강제해 회귀 방지.

### 5.3 회귀 박제: laser keepalive — Jetson hang 시 방치

이건 아찔했다. Jetson 이 빌드/재기동/hang 상태에 들어가면 마지막 SET_LASER on
명령 후 다음 명령이 안 온다. **Mega 는 그 상태로 laser ON 을 유지한다.** 30 초
heartbeat watchdog 는 있었지만 30 초 동안 800 mW 레이저가 켜져 있는 건 이 프로젝트
에선 상상 불가.

Fix: Mega 펌웨어에 **laser keepalive** 를 별도로 도입.

```cpp
// firmware/mega-stepper/src/main.cpp
constexpr uint32_t LASER_KEEPALIVE_TIMEOUT_MS = 2000;
static uint32_t g_last_laser_on_ms = 0;

// CMD_SET_LASER 수신 시:
g_last_laser_on_ms = millis();
g_laser_on = true;

// main loop check_watchdog() 안:
if (g_laser_on && (now_ms - g_last_laser_on_ms) > LASER_KEEPALIVE_TIMEOUT_MS) {
    laser_write(0);
    g_laser_on = false;
}
```

Jetson 이 회복해 다시 SET_LASER on 을 보내면 즉시 재점등. host 는 자기가 자율 off
됐는지 알 필요도 없다. **fail-safe 는 항상 짧은 창 안에서 저절로 안전 상태로
수렴하는 방향으로.**

Host 쪽도 함께 방어: `_apply_laser_manual` 이 auto 모드에서 매 100 ms 강제 off 를
발행해 blink 를 8 Hz 로 만드는 회귀가 있었다. `min-on-time hold` 를 도입해서 track
이 사라진 직후에도 최소 유지 시간을 보장하도록 pipeline.close 를 `_apply(safe_state)`
로 통일했다. LASER_OFF 도 DB 에 기록되고, backlog 밀림 없이 wall-clock 정합 CommandLog
로 발행된다.

---

## 6. Firmware — Arduino Mega 는 왜 아직 살아있나

Legacy 는 RP2040 을 도입한 뒤 Mega 를 폐기하려던 계획이었다. 2026-06-04 결정
번복: **Mega 유지.** 이유:

- 사용자(운영자) 익숙도 우위 — 필드 유지보수의 안전성
- Mega 의 책임이 stepper + endstop + watchdog + laser PWM 만 남아 SW timer 정밀도
  충분 (μs STEP 펄스에 Arduino 표준 loop 로 충분)
- Mega 하드웨어 UART 4 채널 활용 여지 (Serial1 예비, Serial3 RS485 예비)

### 6.1 프로토콜 (proto.h)

Jetson ↔ Mega 는 USB-CDC (`/dev/ttyCH341USB0` → 컨테이너 `/dev/bd-mega`) 위 8-byte
헤더 + payload + CRC 프레임:

- `SYNC` (1) — 재-sync anchor
- `cmd` (1) — CMD_PING / CMD_STEP_MOVE / CMD_SET_LASER / ...
- `seq` (2) — LE
- `payload_len` (1)
- reserved (2)
- header CRC8 (1)
- payload (0~255) + payload CRC8

RX 파서는 SYNC 못 찾으면 1 바이트씩 스킵. 헤더 CRC 깨지면 1 바이트 스킵. payload CRC
깨져도 1 바이트 스킵. USB 노이즈에 강한 stream-safe 파서.

### 6.2 CMD_SET_LASER — 부팅 순간 우선순위

부팅 순간 D8 pin 이 default INPUT (하이임피던스) 이라 driver PWM 입력이 pull-up
이면 순간 ON 이 관측됐다 (사용자 보고 2026-07-10). `setup()` 최상단에 pin 우선 처리:

```cpp
// 부팅 순간 laser pin 우선 OFF 처리
pinMode(PIN_LASER, OUTPUT);
#ifdef BD_LASER_PWM_INVERT
  digitalWrite(PIN_LASER, HIGH);  // active-low driver: HIGH = OFF
#else
  digitalWrite(PIN_LASER, LOW);   // active-high driver: LOW = OFF
#endif
// ... 나머지 pin 설정
laser_write(0);  // Timer2 상태 정합
```

`analogWrite(0)` 은 Timer2 초기화 지연으로 첫 수 μs 부정확 → `digitalWrite` 로
확실히 driver OFF 를 확정한 후 나머지를 준비. **부팅 순간의 μs 도 안전 문제로
다뤄야 하는 게 이 시스템의 성격.**

### 6.3 Watchdog 두 층

Mega 는 watchdog 을 두 층으로 돌린다:

- **General heartbeat (30 s)** — 모든 유효 명령 수신 시 `g_last_heartbeat_ms` 갱신.
  30 초 무음이면 `g_emergency=true`, PTZ stop + laser off.
- **Laser keepalive (2 s)** — laser on 인 상태에서 2 초 안에 재확인 명령이 없으면
  자율 off. 일반 heartbeat 와 별개, laser 만 짧은 창.

두 층인 이유는 유휴 시간이 다르기 때문. 유해 target 감지가 없는 유휴 시간이
대부분이라 짧은 heartbeat 는 유휴 emergency 를 유발한다. 반대로 laser 는 위험
자원이라 짧은 창이 필수.

---

## 7. Network — LAN → Wi-Fi → AP fallback

현장 네트워크는 원한다면 예측 불가능하다. 이더넷 케이블이 뽑히거나, Wi-Fi AP 가
바뀌거나, 인터넷이 아예 없다. 어느 상황에서도 **로컬 UI 는 살아있어야** 한다.

### 7.1 부팅 fallback (`network_fallback.sh`)

```
부팅 시작
  │
  ├─ 5 s: LAN (eno1) 링크 감지 → 있으면 → 종료
  │
  ├─ BD_WIFI_KNOWN_SSIDS 순회 (각 SSID 30 s timeout)
  │
  └─ 모두 실패 → AP 모드 (SSID: birddetect, IP: 192.168.42.1)
        운영자가 폰으로 접속 → bd-api 의 Wi-Fi 관리 UI 에서 새 프로필 등록
```

### 7.2 LIVE LAN down 감지 (NM dispatcher)

부팅 시 1 회 fallback 만으론 시연 중 LAN 케이블 제거 → 자동 무선 전환이 안
됐다. `NetworkManager dispatcher` 훅을 `/etc/NetworkManager/dispatcher.d/` 에 두어
런타임 이벤트를 감지 → `network_fallback.sh` 재실행.

주의사항 여럿:
- `chown root:root` + `chmod 755` — NM 은 world-writable 스크립트 실행 거부
- 이더넷 (`eno/eth/enp/enx`) 만 대상, `docker*/veth*/br-*/l4tbr*` 제외
- **dispatcher 는 blocking 이면 NM timeout** → 반드시 background 로 던지고 즉시
  return. `setsid bash -c "sleep 2 && ..." >> log 2>&1 </dev/null &`
- `bd-ap` 이 이미 activated 이면 재실행 skip (접속된 폰 drop 방지)

### 7.3 회고: docker veth 를 실 이더넷으로 오판

2026-07-13 회귀. 실 LAN 케이블을 뽑았는데 fallback 이 안 돌았다. 이유는
`_check_lan_up` 함수의 필터가 nmcli 의 `ethernet` type 을 그대로 믿었기 때문.
Docker container 의 `veth*`, `docker0`, `br-*`, `l4tbr*` 도 다 ethernet type 이라
"LAN 있음" 으로 오판.

Fix:

```bash
for iface in $(nmcli -t -f DEVICE,TYPE,STATE device | \
                awk -F: '$2=="ethernet" && $3!="unmanaged" && \
                         $1!~/^(veth|docker|br-|l4tbr|usb)/ {print $1}'); do
  state=$(cat "/sys/class/net/${iface}/operstate" 2>/dev/null || echo "unknown")
  if [[ "${state}" == "up" ]]; then
    _log "LAN 링크 감지: ${iface}"
    return 0
  fi
done
```

**교훈**: 도커/컨테이너 위에 시스템 스크립트를 얹을 땐 컨테이너 인프라가 만들어내는
"가상 리소스" 를 항상 제외 목록에 넣어야 한다. 처음부터 화이트리스트로 짜는 게
안전.

---

## 8. 데이터 파이프라인 — 라벨링에서 배포까지

### 8.1 Label Studio 를 왜 쓰나

- 오디오 시간 구간 라벨링 (waveform + spectrogram 동시 표시) 이 편함
- Vision 은 rectangle labels
- **협력 라벨링 팀** 이 동시 작업 가능 (권한 분리, 진척률 dashboard)
- 무엇보다 **SQLite 를 직접 read** 가능. API token 관리 불필요, LS API 버전 업에도
  안정. `pull_ls_vision.py` / `pull_ls_audio.py` 가 host media path 를 그대로
  참조해서 학습 데이터로 변환.

### 8.2 익명화된 예시 — vision label export

```python
# infra/training/pull_ls_vision.py 발췌 (개념적 재구성)

def _image_source(task_data_image: str, media_root: Path) -> Path:
    """task.data.image → 실 host 경로.

    LS 는 파일명을 URL-encoded 로 저장하나 host 파일 시스템은 raw UTF-8 →
    unquote 필수 (한글 파일명 지원).
    """
    decoded = unquote(task_data_image)
    parts = decoded.strip("/").split("/")
    if parts[:2] == ["data", "upload"]:
        return media_root / "/".join(parts[2:])
    return Path(decoded)


def _split_assignment(task_id: int, val_ratio: float) -> str:
    """task_id 해시로 결정론적 train/val 분할."""
    h = int(hashlib.md5(str(task_id).encode()).hexdigest()[:8], 16)
    return "val" if (h / 0xFFFFFFFF) < val_ratio else "train"
```

파일명 예시는 `<contributor>_까마귀_42.jpg` 처럼 익명화된다. 실 파일명·업로더 이름은
학습 스크립트 밖으로 나오지 않는다.

### 8.3 롤링 재학습 (`roll_retrain_vision.sh`)

원-샷 스크립트 하나로:

1. LS Project 6 → images/labels + `data.yaml` (val ratio 분할)
2. YOLOv11n 학습 (ultralytics, fine-tune from previous best.pt)
3. `best.pt → best.onnx` export
4. `metadata.json` 에 val_map50 기록
5. **Promote gate** — 이전 latest 대비 val_map50_95 하락 시 배포 skip
6. `~/models/yolo-latest` symlink 갱신
7. 배포 명령 로그로 프린트 (SCP + TRT engine 빌드 + `systemctl restart birddetect`)

Promote gate 가 있는 이유: **나쁜 annotation 하나가 회귀를 유발할 수 있어서**. r3 가
mAP 는 낮지만 무조건 배포됐다면 실 시연에서 감지가 저조했을 것.

### 8.4 호스트 볼륨 sync 원칙

이건 배포 회귀로 배웠다. `data/ontology/`, `data/sounds/`, `models/` 는 Docker
이미지에 포함하지 않는다. Rebuild 후에도 host `/var/lib/birddetect/` 볼륨으로 별도
sync 필수. Ontology yaml 수정 후 배포하면서 host 볼륨 sync 를 잊었더니 UI 는 신 yaml
을 보는데 perception 은 여전히 구 매핑을 쓰는 상황이 반복돼서 memory 에 못을 박았다.

---

## 9. 회귀 총집합 — 무엇이 어떻게 무너졌나

이 프로젝트에서 실제로 만난 회귀 목록 (익명화된 상태). 각 항목은 커밋 로그에서
확인 가능:

| 회귀 | 증상 | 근본 원인 | Fix |
|---|---|---|---|
| FP16 saturation | 5-class TRT max_score 0.012 | sigmoid channels FP16 dynamic range 밖 | FP32 강제 + memory 박제 |
| safe_bird 오탐 | crow 사진을 safe_bird 66~75% | vision-r2 라벨 부족 | r3 hard negative → r4 200epoch + UI 색 통일 |
| audio "others" 흡수 | 스피커 재생음이 자기 자신을 crow 로 재분류 | 재생 mute window 없음 | threshold ↑ + `harmful_response_enabled` gate |
| audio probe flood | debug probe 이벤트가 실 event 를 도배 | UI 렌더가 source 별 분리 못함 | source counter + audio only recent 추가 |
| dispatcher AP tear-down | LAN 이벤트 재트리거 시 접속 폰 drop | `bd-ap` 활성 체크 없음 | dispatcher 에 activated skip 조건 |
| dispatcher veth 오판 | LAN 뽑아도 fallback 안 돔 | nmcli ethernet type 에 veth 포함 | awk 필터에 blacklist |
| laser 8Hz blink | auto 모드에서 강제 off 매 100 ms | policy loop 이 auto 상태에서 manual off 발행 | min-on-time hold + pipeline.close 통일 |
| laser Jetson hang | hang 시 laser ON 유지 | 30 s heartbeat 뿐 | Mega firmware 에 2 s laser keepalive |
| track_id species 요동 | 한 track 이 crow↔magpie 깜빡임 | frame-per-frame top-1 | track 수명 다수결 + track_id dedup |
| BigInt parse | mega recent 테이블 파싱 실패 | JS BigInt → Number 손실 | 명시 BigInt handling + clips 활성화 |
| CommandLog wall-clock 밀림 | 명령 시각이 backlog 로 밀림 | ZMQ 소비 시각 사용 | wall-clock 직접 발행 override |

이 목록이 나에겐 자산이다. **회귀 하나마다 memory 규칙을 남기고, 같은 회귀는 두 번
안 만나기.** 커밋 메시지의 prefix 도 `fix:` / `revert:` / `hack:` / `debug:` /
`feat:` 로 나눠 검색이 잘 되도록.

---

## 10. 운영·시연 — 원격, kiosk, 전시 뷰

### 10.1 원격 접속

로컬 개발은 LAN SSH. 외부 원격 접속은 Cloudflare tunnel (`<cf-tunnel>`) 로 프록시.
UI 는 8080/tcp → 터널 → HTTPS. SSH 도 별도 터널로.

**중요 규칙**: Docker rebuild + restart 순간 Cloudflare SSH tunnel 은 흔들린다.
배포 중엔 LAN SSH 로 접속해야 안전. Memory 에 박제:

> **feedback-cf-ssh-deploy** — Docker rebuild + restart 순간 cloudflared SSH
> tunnel 은 흔들림. 배포 중엔 LAN SSH 사용.

### 10.2 HDMI 키오스크

Jetson HDMI 출력에는 snap firefox 로 kiosk 모드. `/api/ui?mode=exhibition` 로 관람자용
심플 UI (감지 박스 + 종별 카운트 + laser 상태 만) 를 렌더.

**한 번의 큰 실수**: snap firefox 를 user systemd unit 으로 관리하려다 폭주해
Jetson 을 리부트 시켰다. Memory 에 못 박음:

> **feedback-kiosk-systemd** — snap firefox 키오스크는 user systemd unit 금지
> (폭주 사고). `.desktop autostart` + 자가복구 루프만.

### 10.3 전시 뷰 UX

시연 관람자와 심사자용으로 UI 를 두 모드로 나눔:

- **운영자 모드**: 모든 dashboard + wifi 관리 + PTZ 수동 + laser 슬라이더 + evidence
  세션 토글
- **전시 모드**: 감지 박스 + 종별 카운트 + 최근 이벤트 로그 3 개 + 큰 카메라 프리뷰

박스 색은 도메인 우선 (safe_bird 는 dark, harmful 은 red). 종별 색은 무시. 초기엔
harmful 안에서 종별 색으로 그렸는데 관람자가 색 다양성을 "다른 종은 다른 대응" 으로
오해하는 UX 문제로 통일.

### 10.4 KOLAS evidence 세션

UI 에 "evidence 세션 시작" 토글이 있다. 켜면 `runtime_state.recorder.clips_enabled`
가 true 로 바뀌고, 그 시점부터 감지 이벤트마다 15 초 클립이 mp4 로 저장된다. 매일
04:30 rotate systemd timer 가 오래된 클립을 정리 (default 7 일 보존).

이 세션 안의 모든 클립은 파일명에 evidence session ID 가 박히고, SQLite 의
`session` 테이블 FK 로 감지 이벤트·명령 로그가 연결된다. 심사원이 클립 하나
클릭하면 그 순간의 감지·명령·오디오 이벤트가 wall-clock 정합으로 재구성된다.

---

## 11. 남은 과제

3 개월 만에 처음부터 짠 시스템이라 남은 것도 많다:

- **safe_bird 서브카테고리 재라벨**: 협력 라벨링 팀과 safe_bird 를 heron / swallow /
  tit / wagtail 등 세분화. r5 재학습 후 온전한 6+ class 로 정리.
- **audio head 데이터 보강**: 마이크로 스피커 재생음 회수 회피 mute window 도입.
  각 종별 클립 500+ 목표.
- **각도 스토퍼 / homing 정밀도**: PTZ 물리적 리미트 스토퍼 도입. 현재는 firmware
  min/max endstop 만 있음.
- **KOLAS 정량 지표**: 감지-반응 latency percentile 분석, 종별 confusion matrix,
  현장 실증 report 자동 생성 스크립트.
- **AS5600 encoder 활성화**: 부품 도착 후 `BD_USE_ENCODER` 빌드로 lost step 감지
  기능 활성.
- **ReID**: track re-acquisition 은 시연 후로 보류. Kalman/ByteTrack 도입 논의
  동반.

---

## 12. 회고 — 배운 것들

### 12.1 엣지 AI 는 인프라가 절반이다

모델 정확도만큼 중요한 건 **모델이 살아있게 만드는 인프라**다. YAMNet 이 잘 뽑히더라도
ALSA default 가 잘못 잡혀 마이크가 조용하면 정확도 100% 가 무의미하다. 이 프로젝트
233 커밋 중 절반 이상이 인프라 커밋이었다.

### 12.2 하드웨어와의 경계는 확실히 그어야 한다

Jetson 은 리눅스라 hang 이 있다. Docker container 도 재시작이 있다. Mega 는 그 위에서
자율 fail-safe 를 담당한다. **위험 자원(레이저) 은 가장 아래 층에서 자율 방어**하고,
위 층은 능동 keepalive 로 그 fail-safe 를 지연시키는 구조. 반대로 짜면 상위가 죽었을
때 위험이 노출된다.

### 12.3 회귀는 기록되어야 다음 회귀를 막는다

Memory 에 규칙을 박제하는 습관을 이번에 새로 정착시켰다. `feedback-*.md` 파일이 20 개
가까이 쌓였다. 매번 새 세션에서 그것들을 먼저 훑는 것만으로도 두 번째 만나는 회귀는
5 분 안에 잡힌다. **회고는 즉시, 문서 형태로.**

### 12.4 raw 데이터부터 눈으로 보라

FP16 회귀는 preview.jpg 를 한 번만 봤어도 30 분 안에 잡혔다. 추측을 검증하는 것보다
**raw 를 보는 게 항상 더 빠르다.** 이건 embedded system 뿐 아니라 어느 분야에도
적용되는 것 같다.

### 12.5 협력 라벨링 팀이 없었다면

이 규모의 오디오·비전 라벨링을 혼자 3 개월 안에 못 했을 것이다. LS Project 5/6 에
누적된 라벨 하나하나가 이 시스템의 실제 정확도를 만들었다. 데이터 품질에 대한
합의(캘리브레이션 회의, 라벨링 기준 문서) 를 초반에 다진 것이 결과적으로 회귀를
가장 크게 줄인 투자였다.

---

## 부록 A. 파이프라인 latency 예산

시연 기준 실측 (5 fps 입력, Orin Nano MAXN):

| 단계 | 지연 | 비고 |
|---|---|---|
| capture (v4l2 → SHM) | ~5 ms | 카메라 driver + memcpy |
| gRPC → inference | ~2 ms | UDS + zero-copy |
| YOLOv11n TRT (7-class FP32) | 30~60 ms | 640×640 input, Orin Nano SM |
| perception (tracker + policy) | ~1 ms | Python, ByteTrack |
| ZMQ SUB → control | ~3 ms | msgpack |
| policy → PTZ send | ~2 ms | Pelco-D 7-byte frame |
| PTZ 물리 응답 | 80~200 ms | 카메라 기계 지연 |
| policy → Mega SET_LASER | ~4 ms | USB-CDC RTT |
| 레이저 driver 응답 | <1 ms | analogWrite Timer2 |
| **감지 → 레이저 발동** | **~50~80 ms** | 물리 PTZ 제외, YOLO 지배 |

물리 PTZ 지연이 지배적이다. 그래서 blink 모드로 광 자극을 유지하는 게 실효적.

---

## 부록 B. 저장소 안내

이 블로그 포스트의 근거가 되는 실 코드는 원 저장소의 스냅샷 (`v1.0-blog`) 로 별도
공개판에 저장돼 있습니다. 자격증명, 라벨링 원본, 실 지역 정보는 모두 익명화·제거된
상태입니다.

- 프로젝트 정체성·구조: [README](./README.md)
- 라이선스: MIT

## 부록 C. 환경변수 스키마 (익명화)

배포에 필요한 주요 환경변수:

```bash
# /etc/birddetect.env (예시 — 실 값은 각자 환경에서 채움)

# 카메라 (v4l2 요청 해상도 — 하드웨어 지원 조합 중 근접값 선택.
#  파이프라인은 이후 640×640 로 리사이즈 후 YOLO 입력)
BD_CAPTURE_SOURCE=opencv
BD_CAPTURE_SPEC=0
BD_CAPTURE_WIDTH=1280
BD_CAPTURE_HEIGHT=720

# 추론 backend
BD_INFERENCE_IMAGE=birddetect-inference:latest
BD_INFERENCE_EXTRA_ARGS=--backend trt --model /data/models/best.engine

# 오디오 backend
BD_AUDIO_EXTRA_ARGS=--backend yamnet-onnx \
                    --yamnet-tflite /data/models/yamnet_base.tflite \
                    --yamnet-head   /data/models/yamnet-head.onnx \
                    --yamnet-labels /data/models/yamnet-labels.txt

# PTZ
BD_PTZ_PORT=/dev/ttyTHS1

# 인증 (UI PIN gate + HMAC 서명 시크릿)
BD_AUTH_PIN=<PIN>        # 미설정 시 인증 비활성 (개발 모드)
BD_AUTH_SECRET=<SECRET>  # HMAC 서명 시크릿

# 네트워크 fallback
BD_WIFI_KNOWN_SSIDS="<SSID_1> <SSID_2>"
BD_AP_SSID=<AP_SSID>
BD_AP_PASSWORD=<AP_PASSWORD>  # 8자+
```

## 부록 D. 이 프로젝트가 다룬 것들

한 눈 checklist:

- [x] Multi-process pipeline (SHM + ZMQ + gRPC 조합)
- [x] TensorRT engine build (FP32 5+ class saturation 회고 포함)
- [x] YAMNet embedding + trained head ONNX 배포
- [x] Arduino Mega + PlatformIO C++17 펌웨어 (STEP/DIR + laser PWM + watchdog)
- [x] PTZ Pelco-D RS-485 시리얼 owner 중재
- [x] Docker Compose + systemd oneshot 부팅 자동화
- [x] LAN → Wi-Fi → AP 3-tier network fallback + NM dispatcher hook
- [x] Label Studio SQLite 직접 read → YOLO/YAMNet 학습 파이프라인
- [x] Promote gate 자동 회귀 방지
- [x] FastAPI + WebSocket + MJPEG live UI
- [x] SQLite WAL 정량 로그 + KOLAS evidence 세션
- [x] Cloudflare tunnel 원격 접속 + LAN SSH fallback
- [x] HDMI 키오스크 (snap firefox + .desktop autostart)

---

읽어주셔서 감사합니다. 문의는 이 저장소의 issue 로.
