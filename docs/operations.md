# Operations — 배포, 복구, 보존

무인으로 도는 장비 한 대를 올리고, 바꾸고, 살려 두는 계층이다. 배포 단위는 Docker 이미지
둘과 호스트 볼륨, 환경 파일, 보드 펌웨어로 나뉜다. 장치가 빠졌다 붙거나 프로세스가 죽으면
사람의 개입 없이 원래 상태로 돌아오게 여러 층의 감시를 둔다.

- 원 저장소 대응: `infra/docker/`, `infra/jetson/` (compose, systemd, udev, 감시 스크립트),
  `infra/scripts/` (모델 변환), `infra/backup/`, `tools/sync_recordings.ps1`.

---

## 1. 개요

| 항목 | 값 |
|---|---|
| 실행 환경 | Jetson Orin Nano Super 8 GB, JetPack 6 (L4T R36), Docker + nvidia 런타임 |
| 배포 단위 | 공용 서비스 이미지 1, 추론 이미지 1, 호스트 데이터 볼륨, 환경 파일, 보드 펌웨어 |
| 오케스트레이션 | Docker Compose (컨테이너 7 개) + systemd (스택 on/off 와 호스트 훅) |
| 코드 배포 시간 | 코드만 바뀐 이미지 재빌드 약 17 초 |
| 설정 경계 | 장비별 설정은 `/etc/birddetect.env`, 운영 중 바뀌는 값은 DB 의 `runtime_state` |
| 자동 복구 범위 | 프로세스 종료, USB 오디오·제어보드·카메라 재연결, USB 컨트롤러 정지, 네트워크 경로 이탈, 키오스크 화면 |
| 백업 | DB 스냅샷과 클립을 4 시간마다 외부 노드가 pull, 연속 녹화는 하루 1 회 이관 |

## 2. 배포 단위와 이미지 구성

| 이미지 | 베이스 | 담는 것 | 쓰는 컨테이너 |
|---|---|---|---|
| `birddetect:latest` | `arm64v8/python:3.10-slim-bookworm` | uv 워크스페이스 전체(멤버 16 개), ffmpeg, ALSA, `network-manager` | capture, perception, recorder, api, audio, control |
| `birddetect-inference:latest` | L4T JetPack r36 (약 6 GB) | TensorRT 10, CUDA 12, 추론 서버에 필요한 멤버 5 개 | inference |

서비스 여섯이 한 이미지를 공유하고 compose 의 `command` 만 다르다. GPU 런타임은 추론
이미지에만 둔다. 추론 이미지는 `--system-site-packages` venv 로 JetPack 이 제공하는
`tensorrt` 와 `numpy` 를 그대로 쓴다.

### 레이어 순서

```dockerfile
# infra/docker/Dockerfile.jetson (골격)
FROM arm64v8/python:3.10-slim-bookworm
RUN apt-get install ...                          # 런타임 라이브러리
COPY pyproject.toml uv.lock* /app/               # ① 의존성 선언만
COPY packages/*/pyproject.toml apps/*/pyproject.toml ...   # 멤버별 선언 (실제로는 한 줄씩)
RUN --mount=type=cache,target=/root/.cache/uv \
    uv sync --frozen --all-packages --group dev --no-install-workspace   # ② 서드파티만
RUN uv pip install "numpy<2" onnxruntime tflite-runtime                  # 음향 백엔드 런타임
COPY packages /app/packages                      # ③ 소스
COPY apps /app/apps
RUN --mount=type=cache,target=/root/.cache/uv \
    uv sync --frozen --all-packages --group dev --inexact --no-install-package numpy  # ④ 멤버만
```

| 레이어 | 다시 만들어지는 때 | 쓰는 양 |
|---|---|---|
| ① 선언, ② 서드파티 venv | `pyproject.toml` 또는 `uv.lock` 이 바뀔 때 | venv 약 360 MB |
| ③ 소스, ④ 워크스페이스 멤버(editable) | 코드가 바뀔 때마다 | 수 MB |

Jetson 의 저장장치는 SD 카드다(순차 쓰기 실측 7 MB/s). 빌드 시간은 디스크에 쓰는 양이
정하므로, 코드 변경이 ③④ 만 다시 쓰도록 순서를 고정했다. 코드만 바뀐 재빌드는 약 17 초다.
소스 복사가 의존성 설치보다 앞서는 순서에서는 같은 변경이 393 초였다. `--inexact` 와
`--no-install-package numpy` 는 ② 에서 맞춘 `numpy<2` 와 lock 밖 패키지를 ④ 가 되돌리지
않게 한다.

### 컨테이너 공통 설정

| 설정 | 값 | 목적 |
|---|---|---|
| `restart` | `unless-stopped` | 프로세스가 끝나면 Docker 가 다시 띄운다 |
| `init` | `true` | 신호 전달과 좀비 프로세스 회수 |
| `logging` | `json-file`, 10 MB × 3 | 서비스당 로그 상한 30 MB |
| `ipc` | `host` (perception 제외) | capture 가 만든 POSIX 공유 메모리 링과 ALSA dsnoop 세그먼트를 공유 |
| `healthcheck` | inference 의 50051 TCP 접속, 10 s 주기 | capture 는 inference 가 healthy 가 된 뒤 뜬다 |
| 프로파일 | `core`, `audio`, `control` | 붙어 있는 하드웨어에 맞춰 컨테이너를 고른다 |

## 3. systemd 유닛

```ini
# infra/jetson/systemd/birddetect.service (발췌, 계정·경로 생략)
[Unit]
After=docker.service network-online.target
Requires=docker.service

[Service]
Type=oneshot
RemainAfterExit=yes
EnvironmentFile=-/etc/birddetect.env
ExecStart=/usr/bin/docker compose -f infra/jetson/compose.jetson.yaml --profile core up -d
ExecStop=/usr/bin/docker compose -f infra/jetson/compose.jetson.yaml down
ExecStartPost=-/usr/bin/pkill -f firefox.*kiosk
ExecStopPost=/usr/bin/sudo -n /bin/rm -f /dev/shm/bdcap_main
TimeoutStartSec=180
```

| 지시어 | 하는 일 |
|---|---|
| `EnvironmentFile` | 장비별 설정을 compose 의 변수 치환에 주입한다 |
| `ExecStart` / `ExecStop` | 스택 전체를 올리고 내린다. `audio`, `control` 프로파일은 drop-in 으로 더한다 |
| `ExecStartPost` | 키오스크 브라우저를 끝낸다. 런처의 복구 루프가 새 UI 로 다시 띄운다 |
| `ExecStopPost` | 남은 공유 메모리 링을 지운다. capture 의 종료 처리가 1 차, 이것이 2 차다 |

역할 분담은 한 줄이다. **systemd 는 스택의 on/off 와 호스트 훅을 맡고, 컨테이너 하나하나의
재시작은 Docker 가 맡는다.** 환경 파일을 읽는 주체가 systemd 이므로 스택 재시작은
`systemctl restart birddetect` 로만 한다. compose 의 기본값은 합성 프레임 소스와 더미 추론
백엔드여서, 환경 변수 없이 올리면 하드웨어 없는 개발 구성으로 뜬다.

```mermaid
flowchart TD
    NM["NetworkManager"] --> NF["bd-network-fallback<br/>경로 결정, oneshot"]
    NF --> BD["birddetect.service<br/>환경 파일 주입, compose up"]
    DK["docker.service"] --> BD
    BD --> INF["bd-inference"]
    INF -->|"healthcheck 통과"| CAP["bd-capture"]
    CAP --> PER["bd-perception"]
    PER --> REC["bd-recorder"]
    PER --> CTL["bd-control"]
    REC --> API["bd-api"]
    BD --> AUD["bd-audio"]
    BD -.->|"ExecStartPost"| KIOSK["키오스크 브라우저 재기동"]
```

호스트에는 이 밖에 `bd-network-fallback.service`([`network.md`](./network.md)),
`bd-usb-watchdog.service`(6 절), 터널 커넥터 서비스가 있다.

## 4. 호스트 볼륨과 이미지의 경계

| 바꾸려는 것 | 사는 곳 | 반영 방법 |
|---|---|---|
| 서비스 코드, 대시보드 HTML | `birddetect:latest` | 이미지 재빌드 → 스택 재시작 |
| 추론 서버와 GPU 런타임 | `birddetect-inference:latest` | 따로 빌드 |
| 모델 엔진, 음향 모델, 종 온톨로지, 천적음 파일, 시험 파일 목록 | 호스트 `/var/lib/birddetect` (컨테이너의 `/data`) | 호스트에 파일 복사 |
| DB, 클립, 연속 녹화, 마이크 녹음 | 같은 볼륨 | 운영 데이터. 백업 대상이다 |
| 카메라 소스·해상도, 추론 이미지·백엔드·모델 경로, 음향 백엔드, 인증 비밀, AP 자격증명 | `/etc/birddetect.env` | 파일 수정 → 스택 재시작 |
| 임계값, 레이저 세기, 방제 정책 토글 | DB 의 `runtime_state` | 대시보드에서 변경. 재시작 없이 반영 |
| 제어보드 펌웨어 | 보드 flash | 8 절 |
| udev 규칙, dispatcher 훅, 감시 서비스, 키오스크 autostart | 호스트 | 장비를 세울 때 설치 |

`/data` 아래는 `db/`, `clips/`(`continuous/` 포함), `models/`, `ontology/`, `sounds/`,
`kolas/`, `audio/` 로 나뉜다. `models/` 는 inference 와 audio 에 읽기 전용으로 마운트한다.

이미지에는 코드만 있고 데이터는 없다. 모델과 온톨로지를 이미지 밖에 두면 모델 교체가 이미지
빌드와 무관해지고, 이미지를 다시 만들어도 운영 데이터가 그대로 남는다. 따라서 저장소의
`data/` 아래를 고친 변경은 이미지 빌드와 별개로 호스트 볼륨에 복사해야 반영된다.

## 5. 배포 절차

순서는 push → Jetson 에서 pull → 이미지 빌드(약 17 초) → 바뀐 데이터만 호스트 볼륨에 복사 →
`systemctl restart birddetect` → 확인이다.

재시작 뒤에는 대시보드에서 일곱 서비스의 heartbeat, 실제 카메라 영상, 1 초 주기로 갱신되는
보드 상태를 보고, 추론 서버 로그에서 백엔드가 TensorRT 인지 확인한다.

배포 채널은 LAN SSH 다. 빌드와 재시작 구간에 터널 세션이 끊겨도 Jetson 쪽 작업은 계속
진행되므로, 원격 배포에서는 다시 접속해 결과를 확인한다. 되돌릴 때는 이전 커밋에서 같은
절차로 다시 빌드한다.

## 6. 장치 재연결 자동 복구

컨테이너는 **기동 시점의 장치 노드와 장치 허용 목록**을 쥔다. 장치가 다시 열거되면 번호나
노드가 바뀌므로, 복구의 기본 동작은 "그 장치를 쓰는 컨테이너만 다시 띄운다"이다.

| 장치 | 감지 | 복구 동작 |
|---|---|---|
| USB 오디오 어댑터 | udev `add` (sound card) | 3 s 뒤 `bd-audio` 와 `bd-api` 재시작. 대시보드는 약 10 초 끊긴다 |
| 제어보드 (USB-UART) | udev `add` (tty) | 심볼릭 링크 `/dev/bd-mega` 갱신, `bd-control` 재시작 |
| 제어보드 링크 | `bd-control` 의 1 s 주기 STATUS 폴링 | 전송 유실 5 회 연속이면 exit code 3 으로 종료 → 재시작 정책이 새 노드로 띄운다 |
| 카메라 | 프레임 read 실패가 재시도 3 회(0.5 s 간격)를 넘김 | capture 종료 → 재시작. 기동 시 `FrameRing.create(force=True)` 가 남은 공유 메모리를 지우고 새로 만든다 |
| 공유 메모리 링 | — | `bd-api` 는 프레임마다 이름으로 다시 attach 하므로 capture 가 재시작해도 새 링을 읽는다 |
| USB 컨트롤러 | 커널 로그 (7 절) | 재부팅. systemd 가 스택을 다시 올린다 |
| 네트워크 경로 | NetworkManager dispatcher | [`network.md`](./network.md) |

```
# 99-bd-audio.rules — USB 오디오가 (재)연결되면 두 컨테이너 재시작
ACTION=="add", SUBSYSTEM=="sound", KERNEL=="card*", ATTRS{idVendor}=="1b3f", ATTRS{idProduct}=="2008", \
  RUN+="/usr/bin/systemd-run --no-block --collect --description=bd-audio-reattach /bin/sh -c 'sleep 3; /usr/bin/docker restart bd-audio bd-api'"

# 99-bd-mega.rules — 제어보드 포트 이름 고정 + (재)연결 시 bd-control 재시작
SUBSYSTEM=="tty", ATTRS{idVendor}=="1a86", ATTRS{idProduct}=="55d3", SYMLINK+="bd-mega"
ACTION=="add", SUBSYSTEM=="tty", ATTRS{idVendor}=="1a86", ATTRS{idProduct}=="55d3", \
  RUN+="/usr/bin/systemd-run --no-block --collect --description=bd-mcu-reattach /usr/bin/docker restart bd-control"
```

- udev 의 `RUN` 은 짧게 끝나야 하므로 `systemd-run --no-block` 으로 분리해 실행한다.
- 오디오 쪽의 3 s 는 장치가 준비된 뒤에 스트림을 열기 위한 지연이다.

### 이름 기반 ALSA 지정

ALSA 카드 번호는 열거 순서로 정해진다. USB 오디오가 부팅 뒤에 붙으면 번호가 내장 카드
뒤로 밀리므로, 설정은 번호 대신 카드 이름을 쓴다.

```
# infra/jetson/asound.conf (발췌) — bd-audio, bd-api 에 /etc/asound.conf 로 마운트
pcm.dsnooped {
    type dsnoop
    ipc_key 5432
    slave {
        pcm "hw:Device,0"
        channels 1
        rate 48000
        period_size 1024
        buffer_size 4096
    }
}
```

- `hw:Device,0` 는 카드 번호와 무관하게 USB 오디오 어댑터를 가리킨다. 재생 장치도 같은
  규칙으로 `plughw:Device,0` 를 쓴다.
- `dsnoop` 으로 캡처를 공유한다. 음향 분류(`bd-audio`)와 대시보드 마이크 테스트(`bd-api`)가
  같은 마이크를 동시에 연다. 두 컨테이너가 `ipc: host` 인 이유다.
- 하드웨어 레이트 48 kHz 로 열고, 16 kHz 변환은 기본 PCM 인 `plug` 가 한다
  (`pcm.!default` → `dsnooped`, `ctl.!default` 도 카드 이름 `Device`).

**USB 전원 관리.** udev 규칙으로 xHCI 컨트롤러와 모든 USB 장치의 runtime PM 을
끈다(`power/control=on`). 커널 인자 `usbcore.autosuspend=-1` 을 함께 둔다. 카메라와 마이크가
isochronous 전송을 계속하는 구성에서 컨트롤러가 절전에 들어가지 않게 한다.

## 7. 생존 감시 계층

| 층 | 감시 주체 | 신호와 임계 | 조치 |
|---|---|---|---|
| 프로세스 | Docker | 프로세스 종료 | `restart: unless-stopped` 로 재기동 |
| 서비스 | `bd-api` 의 HeartbeatMonitor | 각 서비스가 5 s 마다 `system.heartbeat` 발행(포트 5570). 15 s 미수신이면 stale | 대시보드에 표시. 재시작하지 않는다 |
| 제어 링크 | `bd-control` | 보드 STATUS 폴링 1 s, 전송 유실 5 회 연속 | 프로세스 종료 → 재기동 |
| 보드 | 펌웨어 워치독 | 레이저 keepalive 2 s, PTZ 이동 프레임 20 s, 유효 명령 30 s | 레이저 OFF, 정지 프레임 송신, 비상 정지 |
| USB | `bd-usb-watchdog.service` | 커널 로그의 호스트 컨트롤러 정지 메시지 | 3 s 뒤 재부팅 |
| 네트워크 | fallback 유닛과 dispatcher 훅 | 이더넷 down | 경로 재결정 |
| 화면 | 키오스크 런처, 페이지 watchdog | 브라우저 종료, 프레임 무갱신 | 재기동, 폴링 재시작 또는 reload |

재시작 권한은 아래층에만 준다. heartbeat 는 "실행 중이지만 멈춘" 상태를 드러내는 관측
지표로만 쓰고 자동 재시작에 연결하지 않는다. 재시작이 다른 재시작을 부르는 고리를 만들지
않기 위해서다. 레이저는 가장 아래층인 보드가 끈다. 호스트의 어느 층이 멈춰도 2 초 뒤에는
꺼진다.

```bash
# infra/jetson/usb-xhci-watchdog.sh (발췌)
MIN_UPTIME=120
journalctl -k -f -n0 | while IFS= read -r line; do
  case "$line" in
    *"HC died"* | *"xHCI host controller not responding"*)
      up=$(cut -d. -f1 /proc/uptime)
      if [ "${up:-0}" -lt "$MIN_UPTIME" ]; then
        continue                                         # 부팅 직후에는 보류
      fi
      sleep 3
      systemctl reboot
      ;;
  esac
done
```

- `-n0` 으로 현재 부팅의 새 메시지만 본다. 부팅 후 120 s 안에는 재부팅하지 않는다. 두
  조건이 재부팅 루프를 막는다.
- 호스트 컨트롤러가 멈추면 카메라·마이크·제어보드가 함께 사라지고 복구 수단이 재부팅뿐이다.
  감시 서비스는 그 재부팅을 즉시 수행해 정지 시간을 줄인다. 서비스 자신은
  `Restart=always` 다.

**키오스크.** 현장 모니터의 브라우저는 데스크톱 세션의 autostart 항목이 런처 스크립트로
띄운다. 세션이 화면 관련 환경 변수를 보장하는 경로이기 때문이다. 런처는 `/health` 가 응답할
때까지 기다렸다가(2 s 간격, 최대 150 회) 브라우저를 띄우고, 종료되면 3 s 뒤 다시 띄운다.
5 초 안에 끝난 실행이 60 초 안에 5 회 쌓이면 60 초 쉰다. 페이지 쪽에서는 7 초 동안 새
프레임이 없으면 폴링을 다시 시작하고, 45 초면 페이지를 reload 한다.

## 8. 모델 교체와 펌웨어 플래시

### 비전 모델

| 단계 | 실행 위치 | 내용 |
|---|---|---|
| 1. 가중치 → ONNX | 어느 PC 든 (CPU) | `export_onnx.sh`. ultralytics 이미지에서 `yolo export format=onnx opset=16 simplify=True`, 입력 크기는 인자(운영 1280) |
| 2. ONNX → TensorRT 엔진 | Jetson | `build_trt_engine.sh`. `trtexec --onnx --saveEngine --memPoolSize=workspace:2048 --useCudaGraph --skipInference` |
| 3. 배치 | Jetson 호스트 | `/var/lib/birddetect/models/` |
| 4. 전환 | `/etc/birddetect.env` | `BD_INFERENCE_EXTRA_ARGS=--backend trt --model /data/models/<엔진>` 뒤 스택 재시작 |
| 5. 검증 | Jetson | 같은 카메라 프레임에서 변환 전후의 최고 신뢰도 비교 |

- **엔진은 Jetson 에서 만든다.** TensorRT 엔진은 GPU 아키텍처와 TensorRT 버전에 묶인다.
- **클래스가 5 개 이상인 모델은 FP32 로 만든다.** 신뢰도 채널의 정밀도를 보존한다.
  정밀도는 빌드 스크립트의 `BD_TRT_PRECISION`(`fp16` | `fp32`)으로 고른다.
- 검증 기준은 일치다. 원 가중치, ONNX, FP32 엔진의 최고 신뢰도는 같은 프레임에서 0.93
  안팎으로 같다.
- 클래스 구성이 바뀌면 perception 의 `--label-map` 을 함께 맞춘다.

### 제어보드 펌웨어

펌웨어는 Jetson 에서 빌드해 올린다. 보드의 USB-UART 가 이미 Jetson 에 연결돼 있고, 펌웨어
소스가 같은 저장소에 있어 코드와 같은 경로(push → pull)로 배포된다.

1. `bd-control` 컨테이너만 정지한다. 시리얼 포트의 소유자는 이 컨테이너 하나다.
2. PlatformIO 로 빌드하고 업로드한다 (`pio run -e esp32s3 -t upload`).
3. 보드 부팅을 2 s 기다린 뒤 `bd-control` 을 다시 시작한다.

플래시 헬퍼 스크립트는 이 순서를 EXIT trap 으로 감싼다. 업로드가 실패해도 `bd-control` 은
다시 올라온다. 그동안 영상, 추론, 녹화, 대시보드는 계속 돈다. 운영 중의 hwlink 는 포트를
열 때 DTR 과 RTS 를 assert 상태로 유지해 보드를 리셋하지 않는다
([`../firmware/esp32s3-ctrl.md`](../firmware/esp32s3-ctrl.md)).

## 9. 데이터 백업과 보존

| 데이터 | Jetson 의 위치와 보존 | 옮겨 가는 곳 | 방식 |
|---|---|---|---|
| SQLite DB | `/data/db/main.sqlite` (WAL) | 외부 GPU 노드, 날짜별 스냅샷 | 4 시간마다 pull |
| 이벤트 클립 | `/data/clips`, 7 일 또는 80 GB | 외부 GPU 노드 | 같은 회차에 증분 rsync |
| 연속 녹화 | `/data/clips/continuous`, 5 분 세그먼트, 같은 보존 정책 | 개발 PC, 날짜별 디렉터리 | 하루 1 회. 검증 뒤 원본 삭제 |

**장치 안의 보존.** recorder 가 10 분마다 보존 스윕을 돈다. 수정 시각이 7 일을 넘은 파일을
지우고, 남은 총량이 80 GB 를 넘으면 오래된 순으로 상한 아래까지 지운다. 운영자가 정탐·오탐을
태깅한 클립은 두 규칙에서 제외한다. 지운 파일과 디스크에서 사라진 파일의 DB 행을 같은
스윕에서 정리한다.

**DB 백업.** 외부 노드의 cron 이 터널 SSH 로 Jetson 에 들어와 가져간다.

```bash
# infra/backup/pull_backup.sh (발췌, 접속 대상 생략)
ssh "$JETSON" 'docker exec bd-recorder python3 -c "
import sqlite3
s = sqlite3.connect(\"/data/db/main.sqlite\")
d = sqlite3.connect(\"/data/_snapshot.sqlite\")
s.backup(d); d.close(); s.close()"'
rsync -az --partial "$JETSON:/var/lib/birddetect/_snapshot.sqlite" "$DEST/db/main-$DATE.sqlite"
rsync -az --partial "$JETSON:/var/lib/birddetect/clips/" "$DEST/clips/"
```

- 쓰는 중인 WAL DB 를 파일로 복사하지 않는다. SQLite 의 온라인 백업 API 로 일관된
  스냅샷을 만든 뒤 그것을 옮긴다.
- pull 방식이다. 받는 노드는 사설망 안에 있어 Jetson 에서 닿지 않고, 터널 SSH 는 Jetson 이
  어느 망에 있든 같다. Jetson 이 꺼져 있으면 그 회차를 건너뛰고 다음 회차에 다시 한다.
- 같은 날의 스냅샷은 같은 파일을 덮어쓴다. pull 스크립트는 30 일이 지난 스냅샷을 지우고,
  받는 노드의 일일 rotate 타이머가 스냅샷 최근 3 개와 클립 3 일치를 남긴다.
- 복원은 스택을 멈추고, 스냅샷을 `main.sqlite` 자리에 두고, `-wal` 과 `-shm` 을 지운 뒤
  스택을 올린다.

**연속 녹화 이관.** 개발 PC 의 예약 작업이 하루 한 번 실행한다.

1. LAN, 터널 순으로 접속 경로를 고른다.
2. 닫힌 세그먼트(마지막 수정 후 2 분 경과)만 대상으로 삼고, 목록 조회 한 번에 크기와 MD5 를
   함께 받는다.
3. 파일마다 복사 → 크기 비교 → MD5 비교. 불일치면 로컬 사본을 지우고 원본을 남긴다.
4. 검증된 파일만 한 번의 명령으로 원본을 지운다. DB 행은 recorder 의 다음 스윕이 정리한다.

대역폭 상한(기본 6 Mbit/s)과 파일 사이 휴지(2 s)를 두어 무선 링크를 점유하지 않는다. 연속
5 회 실패하면 그 회차를 중단한다. 중간에 끊긴 실행은 다음 실행에서 이미 받은 사본을 검증만
하고 이어 간다. Jetson 의 파일을 지우는 것은 recorder 의 보존 스윕과, 검증을 마친 이관
둘뿐이다.

## 관련 문서

- [`architecture.md`](./architecture.md) — 프로세스 구성과 통신
- [`network.md`](./network.md) — 네트워크 fallback 과 원격 접속
- [`recorder.md`](./recorder.md) — 녹화와 보존 정책
- [`dashboard.md`](./dashboard.md) — 상태 패널과 API
- [`models.md`](./models.md) — AI 모델 사양
- [`hardware.md`](./hardware.md) — 부품 구성
- [`../firmware/esp32s3-ctrl.md`](../firmware/esp32s3-ctrl.md) — 제어보드 펌웨어와 워치독
