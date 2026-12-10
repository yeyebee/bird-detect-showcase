# Testing — 테스트 전략

> 카메라, 제어보드, 짐벌, 레이저, 마이크 없이 전체 테스트가 돈다. 장치와 맞닿는 경계를
> `Protocol` 로 선언하고 그 자리에 대역(mock)을 끼워, 운영 코드가 내보낸 바이트와 DB 에 쌓인
> 행으로 판정한다.

- 원 저장소 대응: `apps/*/tests/`, `packages/*/tests/`, `pyproject.toml`, `ruff.toml`, `.pre-commit-config.yaml`.
- 모델과 시스템의 성능 평가는 [`evaluation.md`](./evaluation.md) 와 [`results.md`](./results.md) 에 있다. 이 문서는 코드 테스트만 다룬다.

---

## 1. 개요

| 항목 | 값 |
|---|---|
| 테스트 함수 | 511 개, 파일 68 개 |
| 실행 건수 | 535 건 (매개변수로 펼친 수) |
| 도구 | pytest ≥ 8, FastAPI `TestClient` (httpx), ruff, pre-commit |
| 장치 | 쓰지 않는다. 카메라·제어보드·짐벌·레이저·스피커·마이크·TensorRT 엔진을 대역으로 바꾼다 |
| 프로세스 간 통신 | 실제 ZeroMQ 소켓(`inproc://`), 실제 gRPC 서버(localhost 임시 포트), 실제 공유 메모리 링 |
| 저장소 | 임시 디렉터리의 SQLite. 운영과 같은 스키마와 마이그레이션 코드를 쓴다 |
| 실행 결과 | 535 건 중 531 건 통과, 2 건 건너뜀(POSIX 공유 메모리 필요), 2 건은 Windows 개발 PC 환경 의존(2026-12-09, 73 초) |

테스트는 네 층으로 나뉜다.

| 층 | 대상 | 판정 근거 |
|---|---|---|
| 단위 | 프레임 인코딩, CRC, letterbox, NMS, IoU, 정책 함수, 스키마 검증 | 반환값 |
| 대역 기반 컴포넌트 | 파이프라인 하나 + 대역 장치 | 대역에 쌓인 바이트와 호출 이력 |
| 프로세스 연결 | 파이프라인 둘 이상을 스레드로 띄워 실제 소켓으로 연결 | 끝단에서 받은 이벤트, SQLite 의 행 |
| 물리 모델 시뮬레이션 | 오토포커스 + 유격이 있는 기어열 모델 | 모델 안 렌즈의 실제 위치 |

---

## 2. 규모

| 영역 | 함수 수 | 주로 보는 것 |
|---|---|---|
| bd-api | 154 | 라우트, 인증, 통합 시험 진행, 반응 시간 집계, 보고서, 스트림 |
| bd-control | 83 | 레이저·짐벌·스텝모터 구동, 표적 정책, 오토포커스, 보드 유실 |
| 보드 프레임 (`hwlink`) | 51 | 프레임 인코딩, CRC, 손상된 프레임 거부, 응답 처리 |
| bd-perception | 49 | 트래커, 표적 선정, 클래스 매핑 |
| bd-recorder | 44 | DB 적재, 클립, 보존 정책, 공유 메모리 재접속 |
| bd-inference | 27 | letterbox, 후처리, gRPC 서버 |
| 저장소 계층 (`storage`) | 26 | 스키마와 조회 |
| bd-audio | 18 | 분류기, 입력 소스, 파이프라인 |
| 이벤트 스키마 (`messages`) | 17 | 직렬화 왕복, 검증 |
| bd-capture | 16 | 프레임 소스, 카메라 제어, 종단 연결 |
| 그 밖 (`shmframe`, `telemetry`, `proto`, fusion) | 26 | 공유 메모리 링, heartbeat, 로깅 |

함수 수는 운영자 입력이 전부 지나는 bd-api 가 가장 많고, 출력이 레이저와 모터로 이어지는
bd-control 과 보드 프레임이 그다음이다. 511 개가 535 건이 되는 것은 매개변수화 때문이다.
오토포커스 시뮬레이션 한 함수가 24 건으로, 통합 시험 차시 테스트 한 함수가 2 건으로 펼쳐진다.

---

## 3. 장치 대역 설계

장치를 여는 코드는 얇게 두고, 그 바로 안쪽 경계를 `typing.Protocol` 로 선언한다. 파이프라인은
Protocol 에만 의존하고 구현은 생성자로 주입받는다. 운영에서는 실제 구현이, 테스트에서는 대역이
같은 자리에 들어간다.

```mermaid
flowchart LR
    subgraph APP["운영 코드 = 테스트 대상"]
        PIPE["파이프라인 · 정책"] --> ENC["프레임 인코더 · 디코더<br/>hwlink · Pelco-D"]
    end
    ENC --> SEAM{{"Protocol 경계"}}
    SEAM -->|"운영"| REAL["SerialTransport · PySerialWriter<br/>TRTBackend · OpenCVSource"]
    SEAM -->|"테스트"| MOCK["MockTransport · MockSerialWriter<br/>DummyBackend · SyntheticSource"]
    MOCK --> CHK["나간 바이트 · 호출 이력으로 판정"]
```

| 경계 (Protocol) | 운영 구현 | 대역 | 대역으로 확인하는 것 |
|---|---|---|---|
| `Transport` — 제어보드 시리얼 | `SerialTransport` | `MockTransport` | 나간 프레임의 바이트, 주입한 응답의 해석 |
| `SerialWriter` — 짐벌 RS-485 | `PySerialWriter`, `HwLinkSerialWriter` | `MockSerialWriter` | Pelco-D 7 바이트 프레임과 체크섬 |
| `LaserActuator` | `HwLinkLaserActuator` | `MockLaserActuator` | PWM 호출 이력 |
| `StepperActuator` | `HwLinkStepperActuator` | `MockStepperActuator` | 축, 방향, 스텝 수 |
| `SpeakerActuator` | `SubprocessSpeakerActuator` | `MockSpeakerActuator` | 재생 요청 이력 |
| `FrameSource` — 카메라 | `OpenCVSource` | `SyntheticSource` | 프레임 수와 순서 |
| `InferenceBackend` | `TRTBackend`, `UltralyticsBackend` | `DummyBackend` | gRPC 왕복, 요청과 응답의 `seq` 대응 |
| `AudioSource` — 마이크 | `SoundDeviceSource` | `MockAudioSource` | 청크 크기와 순서 |
| `AudioClassifier` | `YAMNetOnnxClassifier` | `MockClassifier` | 임계값과 debounce 논리 |
| 프로세스 간 소켓 | ZeroMQ TCP | ZeroMQ `inproc://` | 토픽과 스키마의 호환 |
| 운영 DB | SQLite 파일 | 임시 디렉터리의 SQLite | 마이그레이션, 적재, 조회 |

**대역은 규약을 모른다.** `MockTransport` 는 쓴 바이트를 쌓고, 주입된 바이트를 돌려주는 것이
전부다. 프레임 규약을 아는 쪽은 운영 코드와 같은 인코더·디코더다. 대역에 논리가 없으므로
대역과 실제 장치의 동작이 어긋날 여지가 바이트 스트림 한 곳으로 줄어든다.

```python
# packages/hwlink/src/bd_hwlink/transport.py (발췌)
@runtime_checkable
class Transport(Protocol):
    """byte-stream 인터페이스. ``read`` 는 timeout 내 최대 n 바이트."""

    def write(self, data: bytes) -> None: ...
    def read(self, n: int, *, timeout: float | None = None) -> bytes: ...
    def close(self) -> None: ...


class MockTransport:
    """테스트용 in-memory transport."""

    def __init__(self) -> None:
        self._tx = bytearray()
        self._rx = bytearray()
        self.closed = False

    def write(self, data: bytes) -> None:
        if self.closed:
            raise RuntimeError("transport closed")
        self._tx.extend(data)

    def read(self, n: int, *, timeout: float | None = None) -> bytes:
        del timeout                                  # 즉시 반환
        out = bytes(self._rx[:n])
        del self._rx[:n]
        return out

    def inject_rx(self, data: bytes) -> None:        # 보드의 응답을 미리 넣는다
        self._rx.extend(data)

    def drain_tx(self) -> bytes:                     # 실제로 나간 바이트를 꺼낸다
        out = bytes(self._tx)
        self._tx.clear()
        return out
```

테스트는 "무엇을 보냈는가" 를 바이트로 확인한다.

```python
# packages/hwlink/tests/test_client.py (발췌)
def test_ping_writes_correct_frame_and_parses_pong(link_and_transport):
    link, t = link_and_transport
    t.inject_rx(encode(Frame(cmd=int(Resp.PONG), seq=1)))   # 보드의 답

    resp = link.ping()
    assert resp.cmd == int(Resp.PONG)
    assert resp.seq == 1

    parsed, _ = decode(t.drain_tx())                        # 나간 바이트를 운영 디코더로 해석
    assert parsed.cmd == int(Cmd.PING)
    assert parsed.seq == 1
    assert parsed.payload == b""
```

짐벌 경로도 같은 방식이다. `PelcoDPTZActuator` 에 `MockSerialWriter` 를 주입하고, 정책이 낸
속도가 7 바이트 프레임의 몇 번째 바이트에 어떤 값으로 실렸는지를 확인한다.

---

## 4. 프로세스 연결 테스트

운영에서 컨테이너로 나뉜 파이프라인을 한 프로세스 안에서 스레드로 띄우고 실제 소켓으로 잇는다.
토픽 이름, 이벤트 스키마, 좌표 기준처럼 프로세스 사이에서만 드러나는 계약을 여기서 확인한다.
엔드포인트는 테스트마다 고유한 `inproc://` 이름을 써서 서로 섞이지 않는다.

```mermaid
flowchart LR
    T["테스트<br/>InferenceDetection 발행"] -->|"inference.raw"| P["perception<br/>트래커 · 표적 선정"]
    P -->|"perception.target"| C["control<br/>대역 레이저 · 대역 짐벌"]
    P -->|"perception.detection"| R["recorder"]
    C -->|"control.command"| R
    R --> DB["임시 SQLite"]
    DB --> A["테스트<br/>행을 조회해 판정"]
```

| 테스트 파일 | 잇는 구간 | 판정 |
|---|---|---|
| `capture/tests/test_e2e_capture_inference.py` | 합성 프레임 → 공유 메모리 링 → gRPC 스트림 → 더미 백엔드 | 5 프레임에 응답 5 건, `seq` 1~5 순서 유지. 종료 후 공유 메모리 해제 |
| `perception/tests/test_e2e_capture_to_perception.py` | 위 구간 + `inference.raw` → 트래커 → 표적 | 6 프레임이 모두 추론을 거치고, 끝단 구독자가 같은 트랙의 `TargetEvent` 를 받는다 |
| `control/tests/test_e2e_perception_to_control.py` | 추론 결과 → 표적 → 제어 정책 → 대역 장치 | `LASER_ON` · `PTZ_MOVE` 발행, 100 px 오차와 배율 0.5 가 Pelco-D pan 속도 50 으로 실린다 |
| `recorder/tests/test_e2e_full_chain.py` | perception + control + recorder | `detections` 와 `control_commands` 가 함께 쌓이고 세션 집계가 맞는다 |
| `recorder/tests/test_clips_e2e.py` | 공유 메모리 프레임 + 탐지 이벤트 → recorder | 유해조류 탐지에 mp4 클립과 DB 행이 생긴다 |

같은 체인에 비유해조류와 조류가 아닌 클래스를 넣는 테스트가 짝으로 있다. 비유해조류는 탐지 행만
쌓이고 제어 명령이 0 건이며, 조류가 아닌 클래스는 모든 단계에서 버려진다.

---

## 5. 물리 모델과 시간 주입

### 5.1 기어 유격 시뮬레이터

오토포커스는 렌즈 링을 스텝모터로 돌린다. 기어열에는 방향을 바꿀 때 헛도는 구간(유격)이 있고,
그 크기는 반전마다 450~750 스텝 범위에서 달라진다. 초점 피크의 폭은 100 스텝 미만이다. 유격이
피크 폭의 몇 배이므로, 오토포커스 알고리즘의 수렴성은 유격을 모델로 옮겨 검증한다.

```python
# apps/control/tests/test_af_backlash_sim.py (발췌)
@dataclass
class GearSim:
    """스텝 단위 유격 모델 + 엔드스탑 + 선명도."""

    backlash: tuple[int, ...]   # 방향 반전마다 순환 적용되는 유격 용량
    peak: int                   # 초점이 맞는 렌즈 위치
    shaft: int = 0              # 제어보드가 보고하는 누적 스텝 (명령 기준)
    slack: int = 0              # 지금 헛돌고 있는 양
    lens: int = 300             # 렌즈의 실제 위치
    cap: int = 0                # 현재 반전 구간의 유격 용량

    def step(self, direction: int) -> bool:
        """한 스텝. 엔드스탑에 눌리면 False."""
        if direction > 0:
            if self.max_pressed():
                return False
            self.shaft += 1
            if self.slack > 0:
                self.slack -= 1     # 유격을 먹는 동안 렌즈는 움직이지 않는다
            else:
                self.lens += 1
        else:
            if self.min_pressed():
                return False
            self.shaft -= 1
            if self.slack < self.cap:
                self.slack += 1
            else:
                self.lens -= 1
        return True

    def score(self) -> float:       # 좁은 가우시안 피크 (sigma 40 스텝)
        return 15.0 + 5000.0 * math.exp(-(((self.lens - self.peak) / PEAK_SIGMA) ** 2))
```

제어보드가 아는 위치(`shaft`)와 렌즈의 실제 위치(`lens`)를 분리한 것이 요점이다. 운영 코드는
`shaft` 만 읽을 수 있고, 테스트는 `lens` 로 채점한다.

| 항목 | 값 |
|---|---|
| 유격 조합 | `(450,)`, `(650,)`, `(900,)`, `(600, 650, 550)`, `(700, 650)`, `(550, 650)` — 고정 3 종, 반전마다 바뀌는 3 종 |
| 피크 위치 | 60, 700, 761, 1500 (렌즈 범위 0~2190) |
| 케이스 수 | 6 × 4 = 24 |
| 합격 조건 | 종료 상태 `done`, 렌즈가 피크에서 파인 간격(25 스텝) 이내, 가변 유격은 2 간격(50 스텝) 이내, 복귀 후 재측정 점수 ≥ 2500 |
| 실행 방식 | 운영 `ControlPipeline` 의 오토포커스 워커를 그대로 실행. 스텝모터와 보드 상태만 시뮬레이터로, 선명도 샘플은 `GearSim.score` 로 대체 |

24 케이스 모두에서 오토포커스가 피크에 수렴한다. 알고리즘은 [`autofocus.md`](./autofocus.md) 에
있다.

### 5.2 시간과 난수의 주입

기다림과 무작위가 있는 코드는 그 둘을 인자로 받는다. 테스트는 같은 코드를 짧은 시간으로, 고정된
순서로 돌린다.

| 대상 | 주입하는 것 | 테스트에서의 값 |
|---|---|---|
| `TrialRunner` (통합 시험 실행기) | `sleep`, `rng`, `agent_start_timeout` | 대기 시간을 0.04 배로 축소, `random.Random(seed)`, 2.0 초 |
| 오토포커스 워커 | `time.sleep` | 모션·정착 대기를 0 으로 |
| `ControlPipeline` | 표적 타임아웃, 레이저 최소 점등 시간, 보드 상태 폴링 주기 | 0.3 초, 0 또는 2.0 초, 0 초 |
| 보드 링크 heartbeat | 주기, 응답 타임아웃 | 20~50 ms |

통합 시험 실행기의 테스트는 bd-control 을 흉내 내는 스레드(`FakeControl`)를 함께 띄운다. 이
스레드는 운영과 같은 KV 키를 읽어, 수동 on 이 걸리면 `LASER_ON` 행을 기록하고 제어보드 상태
(`mcu.status`)를 보고한다. 보고하는 duty 를 0 이 아닌 값으로 고정하는 옵션으로 "출력 0 설정이
장치에 반영되지 않은 상태" 를 만들 수 있다.

---

## 6. 테스트가 지키는 불변식

| 영역 | 불변식 | 테스트 파일 |
|---|---|---|
| 보드 프레임 | sync, 헤더 CRC, payload CRC 중 하나라도 틀리거나 길이가 모자란 프레임은 디코드되지 않는다 | `hwlink/tests/test_protocol.py` |
| 보드 프레임 | 요청마다 `seq` 가 증가한다. 기대와 다른 응답 타입과 무응답은 예외가 된다 | `hwlink/tests/test_client.py` |
| 보드 프레임 | 수신 스트림 앞에 프레임이 아닌 바이트가 있어도 다음 프레임에서 다시 동기를 맞춘다 | `hwlink/tests/test_esp32_extensions.py` |
| 짐벌 | Pelco-D 프레임은 7 바이트이고 체크섬은 주소~데이터 바이트 합의 mod 256 이다. 속도는 상한에서 잘리고, 액추에이터를 닫으면 정지 프레임이 나간다 | `control/tests/test_actuators_ptz.py` |
| 레이저 | PWM 은 0~255 만 받는다. 액추에이터를 닫으면 off 가 나간다 | `control/tests/test_actuators_laser.py` |
| 제어 | 명령은 상태가 바뀔 때만 나간다. 같은 표적이 반복돼도 추가 명령이 없다 | `control/tests/test_pipeline.py` |
| 제어 | 표적이 타임아웃 시간 동안 없으면 safe state 로 가서 레이저가 꺼진다 | `control/tests/test_pipeline.py` |
| 제어 | 레이저는 켜진 뒤 최소 점등 시간 안에는 자동 off 되지 않는다. 수동 토글은 즉시 반영된다 | `control/tests/test_pipeline.py` |
| 제어 | 비유해조류 표적은 레이저를 켜지 않는다. 수동 모드에서는 표적이 와도 짐벌·레이저 명령이 나가지 않는다 | `control/tests/test_pipeline.py`, `test_policy.py` |
| 제어 | 자동 모드에서 켜진 레이저에 수동 경로가 off 를 덮어쓰지 않는다 | `control/tests/test_pipeline.py` |
| 제어 | 제어보드 유실이 5 회 연속 감지되면 치명 오류로 파이프라인을 멈춰 컨테이너 재시작으로 넘긴다. 일시적 타임아웃은 세지 않는다 | `control/tests/test_mcu_device_lost.py` |
| 오토포커스 | 유격의 크기와 변동에 관계없이 피크에 수렴한다. 조그 입력으로 중단되면 `aborted` 와 사유를 보고한다 | `control/tests/test_af_backlash_sim.py` |
| 추적 | 트랙은 정해진 프레임 수를 채워야 표적이 된다. 비유해조류와 조류가 아닌 클래스는 표적이 되지 않는다 | `perception/tests/test_policy.py`, `test_pipeline.py` |
| 추적 | 정해진 프레임 수 동안 매칭이 없는 트랙은 제거된다. 트랙의 클래스와 종은 이력의 다수결이다 | `perception/tests/test_tracker.py` |
| 추적 | 표적 전환은 점수 차가 margin 을 넘을 때만 일어난다 | `perception/tests/test_policy.py` |
| 추론 | letterbox 좌표 변환은 원본 좌표로 왕복한다. 스트림의 요청과 응답은 1:1 이고, 크기가 맞지 않는 payload 는 거부된다 | `inference/tests/test_letterbox.py`, `test_server.py` |
| 공유 메모리 | 링은 만든 쪽만 해제한다. 요청한 크기보다 작은 세그먼트에는 붙지 않는다. 다른 프로세스가 쓴 프레임을 같은 내용으로 읽는다 | `shmframe/tests/test_ring.py` |
| 공유 메모리 | capture 는 정지 요청에 곧바로 반환하고 공유 메모리를 해제한다 | `capture/tests/test_e2e_capture_inference.py` |
| 녹화 | 같은 이름으로 다시 만들어진 공유 메모리의 새 프레임을 읽는다. 세그먼트가 없으면 그 프레임만 건너뛴다 | `recorder/tests/test_shm_reattach.py` |
| 녹화 | 명령 기록의 시각은 벽시계 기준이다. 발행 시각을 그대로 보존한다 | `recorder/tests/test_handlers.py` |
| 녹화 | 보존 정책은 기간과 용량 상한으로 지우되, 태그된 클립과 영상이 아닌 파일은 지우지 않는다 | `recorder/tests/test_continuous_retention.py` |
| 저장소 | 마이그레이션은 여러 번 실행해도 결과가 같다. 세션을 지우면 딸린 행이 함께 지워진다 | `storage/tests/test_repo.py` |
| 이벤트 스키마 | 이벤트는 인코드와 디코드를 왕복한다. 이벤트 객체는 불변이고 모르는 토픽은 예외다 | `messages/tests/test_codec.py`, `test_events.py` |
| 음향 | 임계값 미만 분류는 발행되지 않는다. 같은 클래스의 연속 분류는 debounce 된다 | `audio/tests/test_pipeline.py` |
| 천적음 | 종별 쿨다운 안에는 다시 재생하지 않는다. 비활성 종과 비유해조류에는 재생하지 않는다 | `api/tests/test_audio_bridge.py` |
| 천적음 | 자기가 낸 천적음이 재생되는 동안의 마이크 분류에는 반응하지 않는다 | `api/tests/test_audio_bridge.py` |
| 인증 | 연속 실패는 잠긴다. 쿠키 없는 API 요청은 401, WebSocket 은 거부된다. 서명이 맞지 않거나 만료된 쿠키는 통과하지 못한다 | `api/tests/test_auth.py` |
| 반응 시간 | 트랙당 첫 명령만 사건이 된다. 체류 중 발동과 구간 이전 탐지는 통계에서 빠지고, 2~10 초의 실제 지연은 통계에 남는다 | `api/tests/test_latency.py` |
| 통합 시험 | 제어보드가 보고한 레이저 duty 가 0 이 아니면 자동 모드로 들어가지 않고 차시는 실패로 기록된다 | `api/tests/test_kolas.py` |
| 통합 시험 | 차시가 완료·거부·포기 어느 쪽으로 끝나도 출력과 배율이 시험 전 값으로 복구된다. 서버가 재시작돼도 복구된다 | `api/tests/test_kolas.py` |
| 통합 시험 | 재생 종료가 확인되지 않은 채 끝난 차시는 자동 모드로 돌아가지 않고 수동으로 남는다 | `api/tests/test_kolas.py` |
| 통합 시험 | 재생 순서에 같은 파일이 겹치지 않고 묶음 순서가 유지된다. 실패한 차시는 다음 차시로 넘어가지 않는다 | `api/tests/test_kolas.py` |

---

## 7. 엄격 설정

**pytest** (`pyproject.toml`)

| 설정 | 효과 |
|---|---|
| `filterwarnings = ["error", …]` | 경고를 오류로 처리한다. 폐기 예정 API 를 쓰면 그 자리에서 실패한다 |
| `--strict-markers` | 등록하지 않은 마커를 쓰면 실패한다 |
| `--strict-config` | 설정 파일의 잘못된 키를 오류로 처리한다 |
| `--import-mode=importlib` | 패키지마다 같은 이름의 테스트 파일이 있어도 충돌하지 않는다 |
| `pythonpath` 에 패키지별 `src` 16 개 | 가상 환경에 패키지를 설치하지 않아도 저장소 루트에서 전체가 돈다 |
| `testpaths = ["packages", "apps"]` | `pytest` 한 번으로 전체를 수집한다 |

**조건부 건너뜀.** 환경에 없는 것이 필요한 테스트는 실패하지 않고 건너뛴다고 표시된다.

| 조건 | 대상 |
|---|---|
| POSIX 공유 메모리 의미론 (`sys.platform == "win32"` 이면 건너뜀) | 공유 메모리 재접속 2 건 |
| `ultralytics` · `torch` 설치와 가중치 파일 (`importorskip`) | 실제 모델로 도는 추론 백엔드 테스트 |
| `ffmpeg` 실행 파일 | H.264 인코더 테스트 |

**lint 와 커밋 훅** (`ruff.toml`, `.pre-commit-config.yaml`)

| 단계 | 검사 |
|---|---|
| ruff lint | pycodestyle, pyflakes, isort, bugbear, pyupgrade, simplify, pylint 부분집합, ruff 고유 규칙. 줄 길이 100 |
| ruff format | 형식 통일 |
| pre-commit | 줄 끝 공백, 파일 끝 개행, YAML·TOML·JSON 문법, 병합 충돌 표식, 10 MB 초과 파일, 개인 키, 줄바꿈 LF 통일 |
| pre-push | `main` 강제 푸시와 삭제 차단, Git LFS 업로드 |

커밋 훅은 형식과 lint 를 맡고, 테스트는 `pytest` 로 직접 실행한다.

---

## 8. 범위

- 테스트가 보는 것은 논리, 바이트 규약, 프로세스 간 스키마다. 프레임 간격과 타임아웃은 짧게 줄여 논리만 본다.
- 모델 정확도와 실제 지연은 녹화본 재추론, 운영 DB, 통합 시험으로 잰다 ([`evaluation.md`](./evaluation.md)).
- 레이저 출력과 짐벌 지향 같은 물리 동작, 펌웨어, TensorRT 엔진의 출력은 현장 절차와 통합 시험에서 확인한다.

---

## 관련 문서

- [`evaluation.md`](./evaluation.md) — 모델과 시스템의 평가 방법
- [`results.md`](./results.md) — 2026-11-26 통합 시험 결과
- [`architecture.md`](./architecture.md) — 프로세스 구성과 통신
- [`messages.md`](./messages.md) — 이벤트 스키마와 토픽
- [`control.md`](./control.md) — 제어 정책과 보드 프레임
- [`autofocus.md`](./autofocus.md) — 오토포커스 알고리즘
- [`hardware.md`](./hardware.md) — 부품 구성
