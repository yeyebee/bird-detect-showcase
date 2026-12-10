# Control — 표적 추적과 방제 구동

`bd-control` 은 파이프라인의 실행 계층이다. perception 이 고른 표적 하나를 받아 팬·틸트
속도와 레이저 점등을 결정하고, 제어보드를 거쳐 장치를 움직인다. 운영자의 수동 명령과
오토포커스도 같은 프로세스가 처리한다.

- 원 저장소 대응: `apps/control/src/bd_control/` — `pipeline.py` (메인 루프),
  `policy.py` (제어 결정), `actuators/` (장치별 구현), `packages/hwlink/` (보드 프레임).

---

## 1. 개요

| 항목 | 값 |
|---|---|
| 프로세스 | `bd-control` 컨테이너 1 개, 단일 메인 루프 |
| 입력 | `perception.target` (TargetEvent, 5557) · `control.command.manual` (PtzManualCommand, 5561) · `capture.focus` (FocusScoreEvent, 5559) |
| 출력 | 제어보드 hwlink 명령 · `control.command` (CommandLog, 5558) · KV `mcu.status`, `af.status` |
| 루프 주기 | ZMQ poll 100 ms. 표적 이벤트는 캡처 주기(5 fps, 200 ms)로 온다 |
| 구동 대상 | 팬·틸트 PTS-308, 520 nm 레이저, 줌·포커스 스텝모터 2 축 |
| 시리얼 소유 | `bd-control` 단독. hwlink 클라이언트 1 개를 락으로 직렬화 |
| 호스트 타임아웃 | 표적 미수신 1 s → 안전 상태 |
| 보드 타임아웃 | 레이저 keepalive 2 s · 팬·틸트 dead-man 20 s · 워치독 30 s |

## 2. 구성 요소

| 요소 | 모델 · 규격 | 설정값 |
|---|---|---|
| 팬·틸트 | PTS-308, Pelco-D over RS-485 | 9600 bps, 장치 주소 1, 속도 0x00~0x3F |
| 레이저 | 520 nm 녹색 800 mW, 정전류 드라이버 | PWM 1 kHz 8-bit, duty 0~255 |
| 제어보드 | ESP32-S3, CH343 USB-UART | 115200 bps, hwlink 프레임, 응답 타임아웃 1 s |
| 이벤트 버스 | ZeroMQ PUB/SUB + msgpack | SUB 3 토픽, PUB 1 토픽 |
| 런타임 설정 | SQLite WAL 의 `runtime_state` KV | 표적 이벤트마다 읽는다 |

액추에이터는 `typing.Protocol` 로 정의하고, 메인 루프는 Protocol 만 안다.

| Protocol | 운영 구현 | 다른 구현 |
|---|---|---|
| `PTZActuator` | `PelcoDPTZActuator` + `HwLinkSerialWriter` (보드 중계) | `PySerialWriter` (USB-RS485 직결), `MockSerialWriter` |
| `LaserActuator` | `HwLinkLaserActuator` (보드 PWM) | `GPIOPWMLaserActuator` (Jetson PWM 핀), `MockLaserActuator` |
| `StepperActuator` | `HwLinkStepperActuator` | `MockStepperActuator` |

`PelcoDPTZActuator` 는 바이트를 쓰는 `SerialWriter` 에만 의존한다. 팬·틸트 경로를 직결에서
보드 중계로 바꾸는 일은 writer 구현 하나의 교체다.

## 3. 아키텍처

```mermaid
flowchart LR
  subgraph CTL["bd-control"]
    LOOP["메인 루프<br/>poll 100 ms"] --> POL["ControlPolicy"]
    POL --> ACT["액추에이터 Protocol"]
    AF["AF 워커 스레드"] --> ACT
    ACT --> LINK["HwLink<br/>락 · seq · 응답 매칭"]
  end
  PER["bd-perception"] -->|"perception.target"| LOOP
  API["bd-api<br/>대시보드"] -->|"control.command.manual"| LOOP
  CAP["bd-capture"] -->|"capture.focus"| LOOP
  LINK <-->|"USB-UART 115200<br/>hwlink 프레임"| MCU["제어보드<br/>ESP32-S3"]
  MCU -->|"RS-485 Pelco-D"| PTZ(["PTS-308"])
  MCU -->|"PWM 1 kHz"| LAS(["레이저"])
  MCU --> STP(["줌 · 포커스 스텝모터"])
  LOOP -->|"control.command"| REC["bd-recorder · bd-api"]
  LOOP <-->|"runtime_state KV"| DB[("SQLite WAL")]
```

| 스레드 | 일 | 주기 |
|---|---|---|
| 메인 루프 | 이벤트 수신, 정책, 액추에이터 호출, 명령 로그 | poll 100 ms |
| `hwlink-heartbeat` | 보드에 `PING` | 5 s |
| `af-sweep` | 오토포커스 ([`autofocus.md`](./autofocus.md)) | 요청 시 1 회 |

- 시리얼 포트는 한 프로세스가 연다. `HwLink` 의 락이 "명령 전송 → 응답 수신" 한 쌍을
  원자 단위로 묶으므로 세 스레드의 프레임이 섞이지 않는다.
- 액추에이터 명령은 직전 값과 다를 때만 나간다. 같은 속도·같은 점등 상태를 반복해
  보내지 않는다.
- 액추에이터를 호출한 명령은 모두 `control.command` 로 발행된다. 실패한 호출도 `error`
  필드를 채워 발행하고, 루프는 계속 돈다.

## 4. 제어 루프

```mermaid
flowchart TD
  ST["보드 상태 폴링<br/>1 s 마다 GET_STATUS → KV mcu.status"] --> P{"ZMQ poll<br/>100 ms"}
  P -->|"perception.target"| T1["튜닝 KV 읽기"]
  T1 --> T2{"ptz_auto_mode 가 auto"}
  T2 -->|"아니오"| ST
  T2 -->|"예"| T3["policy.decide<br/>오차 · EMA · 데드존 · 속도 · 레이저"]
  T3 --> T4["레이저 수동 override"]
  T4 --> T5["apply<br/>변화분만 구동, CommandLog 발행"]
  T5 --> ST
  P -->|"control.command.manual"| M["수동 명령 실행<br/>CommandLog 발행"] --> ST
  P -->|"capture.focus"| F["최신 선명도 보관"] --> ST
  P -->|"수신 없음"| I1["표적 타임아웃 검사"] --> I2["레이저 수동 KV 반영"] --> I3["레이저 keepalive"] --> ST
```

표적 이벤트가 오면 결정과 구동이 같은 반복 안에서 끝난다. 수신이 없는 반복(유휴 tick)은
타임아웃, 수동 레이저 전환, keepalive 를 처리한다. 블로킹이 긴 오토포커스만 워커 스레드로
분리해 메인 루프의 100 ms 주기를 지킨다.

## 5. 제어 결정

`ControlPolicy.decide()` 는 표적 중심 좌표를 팬·틸트 속도와 레이저 값으로 바꾼다. 상태는
EMA 누적값 둘뿐이다.

```
e_x = (x − W/2) + cal_x            # 팬 오차 (px), 오른쪽이 양수
e_y = (H/2 − y) + cal_y            # 틸트 오차 (px), 화면 위쪽이 양수
s   ← α·e + (1 − α)·s              # EMA 스무딩 (축별)
d   = hypot(s_x, s_y)
데드존:  d < T(zoom) · m_dz  →  pan = tilt = 0
그 밖:   pan  = clamp(int(s_x · k_pan),  ±0x3F)
         tilt = clamp(int(s_y · k_tilt), ±0x3F)
레이저:  class_name == harmful_bird → 255, 아니면 0
```

| 파라미터 | 기본값 | 조정 경로 | 뜻 |
|---|---|---|---|
| `W × H` | 운영 1280×720 | 기동 인자 `--frame` | 화면 중앙 계산. 캡처 해상도와 같게 준다 |
| `cal_x`, `cal_y` | 0, 0 px | `--cal-x`, `--cal-y` | 영점 보정. 카메라 광축과 레이저 광축의 픽셀 오프셋 |
| `α` (`smoothing_alpha`) | 0.3 | KV `ctrl.smoothing_alpha` | EMA 계수. 작을수록 부드럽다 |
| `k_pan`, `k_tilt` | 0.15 | KV `ctrl.pan_multiplier`, `ctrl.tilt_multiplier` | 오차(px) → Pelco-D 속도 배율, 축별 |
| `m_dz` (`deadzone_multiplier`) | 1.0 | `--deadzone-mult` | 데드존 임계 배율 |
| 최고 속도 | 0x3F | — | Pelco-D 속도 상한 |

데드존 임계 `T(zoom)` 는 줌 배율 2.0 이하에서 15 px, 5.0 이하에서 10 px, 그 위에서 5 px 다.
줌이 클수록 같은 픽셀 오차가 작은 각도이므로 더 작은 오차까지 추적한다.

- **데드존은 스무딩 뒤의 벡터 크기로 판정한다.** 프레임 하나의 박스 떨림이 정지 상태의
  팬·틸트를 깨우지 않는다.
- **속도는 오차에 비례하고 상한에서 포화한다.** 배율 0.15 에서 오차 420 px 이상은 최고
  속도 0x3F 다. 오차가 200 px 로 유지되면 속도는 9 → 15 → 19 → 22 → 24 로 올라 30 에
  수렴한다(α = 0.3, 5 fps 에서 프레임당 한 단계).
- **EMA 상태는 조건이 바뀌면 0 에서 다시 쌓는다.** 배율이 바뀌면 정책 객체를 새로 만들고,
  표적이 끊기면 `safe_state()` 가 누적값을 지운다. 다음 표적의 첫 속도가 이전 표적의 잔여
  오차에 끌려가지 않는다.

## 6. 팬·틸트 구동

PTS-308 은 Pelco-D 7 바이트 프레임을 받는다. 응답은 없다.

| 바이트 | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| 필드 | sync | address | cmd1 | cmd2 | data1 | data2 | checksum |
| 값 | `0xFF` | 장치 주소 (운영 1) | `0x00` | 방향 비트의 OR | 팬 속도 0x00~0x3F | 틸트 속도 0x00~0x3F | 바이트 1~5 의 합 mod 256 |

| cmd2 비트 | `0x02` | `0x04` | `0x08` | `0x10` | `0x20` / `0x40` |
|---|---|---|---|---|---|
| 이름 | Pan Right | Pan Left | Tilt Up | Tilt Down | Zoom Tele / Wide |
| 보내는 조건 | 팬 > 0 | 팬 < 0 | 틸트 < 0 | 틸트 > 0 | 수동 줌 명령 |

부호 있는 속도는 방향 비트와 절댓값으로 나뉜다. 틸트의 부호는 설치된 팬·틸트의 실제 구동
방향에 맞춘 규약이다. 예를 들어 팬 속도 +30 은 `FF 01 00 02 1E 00 21`, 정지는
`FF 01 00 00 00 00 01` 이다.

`PelcoDPTZActuator` 가 만든 프레임을 `HwLinkSerialWriter` 가 hwlink `PTZ_RAW` (payload
1~64 바이트)로 싸서 보낸다. 제어보드는 payload 를 RS-485 로 그대로 내보내고 `ACK` 를
돌려주며, 이동 프레임인지 정지 프레임인지만 판별해 dead-man 타이머(20 s)를 건다
([`../firmware/esp32s3-ctrl.md`](../firmware/esp32s3-ctrl.md)). 팬·틸트는 마지막 명령을 계속
수행하는 장치이므로 정지는 항상 명시적인 정지 프레임으로 보낸다.

## 7. 레이저 제어

### 7.1 발사 조건과 세기

perception 은 유해조류로 안정 분류되고 수명·위협도 기준을 넘은 트랙만 표적으로 발행한다
([`perception.md`](./perception.md)). 정책은 그 표적의 `class_name` 이 `harmful_bird` 이면
점등을 요청한다. 추가 지연 조건은 두지 않는다.

정책이 내는 값은 "켠다 / 끈다" 다. 실제 duty 는 KV `laser.pwm` (0~255, 대시보드
슬라이더)이 정하고, `HwLinkLaserActuator` 가 `SET_LASER [on, duty]` 로 보낸다. duty 가 0 이면
명령과 응답은 그대로 오가고 출력만 꺼진다. 통합 시험은 이 설정으로 명령 경로를 잰다.

### 7.2 상태

```mermaid
stateDiagram-v2
  [*] --> OFF
  OFF --> ON: 점등 요청
  ON --> ON: keepalive 1 s 재전송
  ON --> ON: 소등 요청, 점등 후 min_on_sec 미만이면 유지
  ON --> OFF: 소등 요청, min_on_sec 경과
  ON --> OFF: 수동 off, 즉시
  ON --> OFF: 보드 keepalive 2 s 만료
```

| KV | 기본값 | 범위 | 뜻 |
|---|---|---|---|
| `laser.pwm` | 대시보드 설정값 | 0~255 | 점등 duty |
| `laser.min_on_sec` | 2.0 | 0~10 | 최소 점등 유지. 0 이면 끔 |

점등 요청 한 번에 `SET_LASER on` 을 보내고, 켜져 있는 동안 keepalive 로 유지한다. 운영은
연속 점등(CW)이다.

### 7.3 최소 점등 유지 (min-on hold)

트랙이 짧게 끊겼다 이어질 때 레이저가 깜빡이지 않도록, 켜진 뒤 `laser.min_on_sec` 안의
소등 요청은 적용하지 않는다. 수동 토글은 hold 를 거치지 않는다.

```python
# apps/control/src/bd_control/pipeline.py — ControlPipeline._apply (발췌)
target_pwm = d.laser_pwm
if (
    target_pwm == 0
    and self._last_laser > 0
    and reason != "laser_manual_toggle"
    and self._laser_min_on_sec > 0
):
    elapsed = time.monotonic() - self._laser_on_since
    if elapsed < self._laser_min_on_sec:
        target_pwm = self._last_laser  # hold
if target_pwm != self._last_laser:
    self._exec_laser(d, target_ev)
    if target_pwm > 0 and self._last_laser == 0:
        self._laser_on_since = time.monotonic()  # 새로 켜짐 → hold 타이머 시작
    elif target_pwm == 0:
        self._laser_on_since = 0.0
    self._last_laser = target_pwm
    self._last_laser_keepalive = time.monotonic()
```

### 7.4 keepalive 와 보드 워치독

| 타이머 | 값 | 위치 |
|---|---|---|
| 호스트 keepalive 주기 | 1 s | `ControlPipeline._laser_keepalive_sec` |
| 보드 keepalive 창 | 2 s | 펌웨어 `LASER_KEEPALIVE_TIMEOUT_MS` |

- 보드는 `SET_LASER on` 을 받을 때마다 타이머를 다시 건다. 2 초 동안 on 이 없으면 스스로
  끈다. 호스트 프로세스가 멈추거나 링크가 끊기면 레이저는 2 초 안에 꺼진다.
- 창이 주기의 두 배다. 재전송 한 번이 늦거나 빠져도 출력은 유지된다.
- keepalive 는 `laser.on()` 으로 보낸다. duty 는 액추에이터가 가진 현재 설정값이므로
  재전송이 슬라이더 값을 덮어쓰지 않는다. 점등·소등 명령 자체도 keepalive 를 겸한다.

## 8. 안전 상태

안전 상태는 "팬·틸트 정지, 레이저 소등, EMA 초기화" 다. 호스트와 보드가 층을 나눠 맡는다.

| 층 | 조건 | 동작 |
|---|---|---|
| 호스트 · 표적 타임아웃 | 표적 이벤트가 1 s (`--target-timeout`) 동안 없음 | 정지 프레임, 소등 요청, `SAFE_STATE` 로그 1 건 |
| 호스트 · 종료 | SIGINT / SIGTERM | 안전 상태 발행 후 정지 프레임, 스텝모터 정지, 레이저 off 전송 |
| 호스트 · 링크 유실 | 장치 유실 오류 5 회 연속 (약 5 s) | 종료 코드 3 으로 끝나고 컨테이너 재시작 정책이 다시 띄운다 |
| 보드 · 레이저 keepalive | on 명령 2 s 미수신 | 레이저 off |
| 보드 · 팬·틸트 dead-man | 이동 프레임 뒤 20 s 동안 새 프레임 없음 | 정지 프레임 자체 송신 |
| 보드 · 워치독 | 유효 프레임 30 s 미수신 | 비상 상태: 모터 정지, 레이저 off, 팬·틸트 정지 |

표적 타임아웃은 유휴 tick 에서 검사하고, 한 번 발동하면 다음 표적이 올 때까지 다시
발동하지 않는다. 이미 정지·소등 상태이면 명령을 보내지 않는다.

소등 요청은 7.3 의 hold 를 거친다. hold 는 점등 시각에서, 타임아웃은 마지막 표적
이벤트에서 잰다. perception 은 검출이 끊긴 트랙을 max-missing 10 프레임(5 fps 에서 2 s)
동안 유지하며 표적 이벤트를 이어 보내므로, 운영 설정에서 타임아웃은 점등 3 s 뒤부터
발동하고 hold 구간(2 s) 밖에 있다.

## 9. 자동 · 수동 중재

모드는 KV 두 개로 정한다. 대시보드가 쓰고 `bd-control` 이 읽는다.

| KV | 값 | 효과 |
|---|---|---|
| `ptz_auto_mode` | `auto` · `manual` | `auto` 일 때만 표적 이벤트를 정책에 넘긴다. 읽기에 실패하면 `manual` 로 본다 |
| `laser_auto_mode` | `auto` · `manual` | `manual` 이면 정책의 레이저 결정을 `laser_manual_state` 로 덮어쓴다 |
| `laser_manual_state` | `on` · `off` | 수동 모드의 점등 상태 |

수동 명령은 `PtzManualCommand` 한 종류로 오고, `kind` 로 나뉜다.

| kind | 동작 | 명령 로그 |
|---|---|---|
| `move` | 팬·틸트를 지정 속도로 구동 (둘 다 0 이면 정지) | `PTZ_MOVE` / `PTZ_STOP` |
| `stop` | 팬·틸트 정지 | `PTZ_STOP` |
| `zoom` | Pelco-D 줌 방향 프레임 | `ZOOM_MOVE` |
| `step` | 줌·포커스 스텝모터 조그 (축, 방향, 스텝 수, 속도) | `STEP_MOVE` / `STEP_STOP` |
| `af` | 오토포커스 1 회 실행 | `AF_RUN` |
| `mcu_reset` | 보드 비상·축 fault 해제 (`EMERGENCY_RESET`) | `MCU_RESET` |

- **같은 스레드, 순차 처리.** 수동 명령과 표적 이벤트는 같은 SUB 소켓으로 들어와 메인
  루프가 하나씩 처리한다. 두 경로가 동시에 장치를 잡는 순간이 없다.
- **수동 모드의 타임아웃.** `manual` 에서는 표적 수신 시각을 갱신하지 않는다. 표적
  타임아웃이 운영자가 건 수동 구동을 멈추지 않는다.
- **수동 레이저는 edge 로 반영한다.** 유휴 tick 마다 KV 를 읽어 값이 바뀐 순간에만 명령을
  낸다. 표적 이벤트를 기다리지 않으므로 KV 변경에서 명령까지는 유휴 tick 한 번(100 ms)이다.
  `manual → auto` 로 돌아오는 순간 켜져 있었으면 off 를 한 번 내고, 이후는 정책이 결정한다.
  `auto` 가 유지되는 동안에는 아무 명령도 내지 않는다.
- **조그가 오토포커스보다 우선한다.** 스텝모터 조그가 오면 진행 중인 AF 를 중단한다. AF
  중에 오는 조그 정지는 무시한다.
- **MCU 리셋은 AF 를 먼저 중단한다.** 그 뒤 보드에 해제 명령을 보내고 상태를 즉시 다시 읽는다.

## 10. 명령 로그

`control.command` 토픽의 `CommandLog` 는 recorder 가 SQLite `control_commands` 테이블에
적재한다. 일일 보고서의 명령 종류별 건수와 쫓아냄 결과 집계가 이 테이블에서 나온다.

| 필드 | 뜻 |
|---|---|
| `command_type` | `PTZ_MOVE` · `PTZ_STOP` · `ZOOM_MOVE` · `LASER_ON` · `LASER_OFF` · `LASER_PWM` · `STEP_MOVE` · `STEP_STOP` · `AF_RUN` · `MCU_RESET` · `SAFE_STATE` |
| `command_ts_ns` | 액추에이터 호출 직전의 wall-clock (ns) |
| `execution_ts_ns` | 호출이 돌아온 직후의 wall-clock (ns) |
| `response_time_ms` | `(execution_ts_ns − command_ts_ns) / 1e6`. 보드 중계 경로에서는 보드의 `ACK` 까지 포함한다 |
| `target_x`, `target_y` | 팬·틸트 명령을 낸 표적 중심 (px) |
| `pwm_value` | 레이저 명령의 값 |
| `track_id` | 자동 추적 명령의 트랙 ID. 수동 명령과 `SAFE_STATE` 는 비어 있다 |
| `error` | 액추에이터 예외 문자열. 정상이면 비어 있다 |

시각은 명령을 낸 쪽에서 찍고, recorder 는 그 값을 그대로 저장한다. 버스 지연이 반응 시간에
섞이지 않는다.

같은 루프가 1 초마다 보드에 `GET_STATUS` 를 보내 결과를 KV `mcu.status` 에 JSON 으로 쓰고,
api 가 이 KV 를 읽어 대시보드에 낸다. 시리얼을 여는 프로세스를 늘리지 않고 보드 상태가
화면까지 올라간다. JSON 은 보드 STATUS 의 8 개 필드에 기록 시각, 재동기로 버린 바이트 수,
비요청 이벤트 수를 더한 것이고, 폴링이 실패하면 `error` 를 담는다.

## 11. 확인된 동작

| 항목 | 값 | 조건 |
|---|---|---|
| 레이저 반응 시간 | 평균 426 ms, 최대 598 ms. 8 / 8 차시가 2 초 이내 | 통합 시험의 유해조류 8 차시. 첫 탐지 프레임 → 보드 응답 |
| 비유해조류 차시의 레이저 명령 | 0 건 | 2 차시 |
| 호스트 → 보드 명령 응답 | 평균 1.87 ms | 같은 날 제어 명령 282 건 |
| 점등과 소등의 짝 | `LASER_ON` 87 · `LASER_OFF` 87 · `SAFE_STATE` 88 | 같은 날 전체 로그 |
| 자동화 테스트 | `bd-control` 83 개, hwlink 51 개 | Mock 액추에이터와 Mock transport |

측정 조건: 캡처 5 fps, 표적 확정 3 프레임. 반응 시간의 약 400 ms 는 확정 구간이고 통신은
2 ms 다. 시험 중 레이저 duty 는 0 으로 고정했다. 상세는 [`results.md`](./results.md).

---

## 관련 문서

- [`perception.md`](./perception.md) — 표적을 고르는 규칙
- [`autofocus.md`](./autofocus.md) — 포커스 축 탐색 알고리즘
- [`../firmware/esp32s3-ctrl.md`](../firmware/esp32s3-ctrl.md) — 제어보드 펌웨어와 hwlink 프레임
- [`hardware.md`](./hardware.md) — 부품 구성
- [`messages.md`](./messages.md) — 이벤트 스키마
- [`audio.md`](./audio.md) — 천적음 재생 (bd-api 가 맡는다)
