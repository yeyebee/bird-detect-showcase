# bd-control — perception → policy → actuator

`bd-control` 은 8-프로세스 파이프라인의 마지막 실행 계층이다. `bd-perception` 이
발행하는 `perception.target` 을 ZMQ SUB 로 받아 policy 에 통과시키고, 그 결정을
PTZ (Pelco-D over RS-485), 레이저 (Mega D8 PWM), 스피커 (subprocess) 로 그대로
내보낸다. 모든 명령은 `control.command` (CommandLog) 로 다시 발행되고, recorder 가
SQLite 에 정량 로그로 적재한다.

> **v1.1 (2026-11).** 제어 MCU 가 Arduino Mega 에서 ESP32-S3 제어보드로 바뀌었다.
> 본문의 "Mega" 는 v1.0 시점 기록이고, policy · keepalive · blink · cooldown · manual
> 규칙은 그대로 유효하다. 바뀐 것은 문서 뒤쪽의
> [v1.1 절](#v11--제어보드-교체-뒤-바뀐-것) 에 모았다.

원 저장소 대응:

- `apps/control/src/bd_control/pipeline.py` — SUB 수신, policy 결정, actuator dispatch 를
  잇는 흐름
- `apps/control/src/bd_control/policy.py` — ControlPolicy / ControlDecision
- `apps/control/src/bd_control/actuators/` — Protocol 과 각 구현

---

## 데이터 흐름

```mermaid
flowchart TD
  T["perception.target<br/>(TargetEvent)"]
  subgraph RUN["ControlPipeline.run()"]
    S1["_refresh_tuning()<br/>runtime_state KV 조회 (WAL 무부담)"]
    S2["_is_auto_mode()<br/>ptz_auto_mode / laser_auto_mode"]
    S3["policy.decide()<br/>deadzone / smoothing / laser_pwm"]
    S4["_maybe_override_laser<br/>laser manual override"]
    S5["_apply()<br/>actuator dispatch + CommandLog PUB"]
    S1 --> S2 --> S3 --> S4 --> S5
  end
  T --> S1
  S5 --> PTZ["PTZActuator<br/>(Pelco-D/RS-485)"]
  S5 --> LAS["LaserActuator<br/>(Mega/Jetson PWM)"]
  S5 --> SPK["SpeakerActuator<br/>(aplay subprocess)"]
```

경계 원칙:

- pipeline 은 **얇다**. policy 결정, actuator 위임, 명령 로그 PUB 만 하고 자체 정책은
  두지 않는다.
- pipeline 은 actuator 를 **Protocol 로만** 안다. 실 하드웨어, Mock, Jetson GPIO,
  Mega 위임을 자유롭게 교체한다.
- KV 정책 (`ptz_auto_mode` / `laser_auto_mode` / `laser.pwm` / `laser.fire_mode`) 은
  운영자 UI 가 SQLite `runtime_state` 에 쓰고, pipeline 이 target 을 받을 때마다 읽는다.
  polling 은 하지 않고, 100 ms poll timeout 마다 laser manual 만 즉시 반영한다.

---

## PTZ (Pelco-D)

레거시 돔 카메라(RS-485)와 호환하기 위해 Pelco-D 프로토콜을 유지한다. USB-RS485
동글에 pyserial 로 직결한다. 응답이 없는 write-only 링크라 `SerialWriter` Protocol 로
추상화한다 (`base.py`).

v1.1: 이 추상화 덕에 PTZ 경로 교체가 writer 하나였다. `PySerialWriter` (직결) 옆에
`HwLinkSerialWriter` 를 두었고, 이 writer 는 같은 7 바이트 프레임을 hwlink `PTZ_RAW`
로 싸서 제어보드에 보낸다. 보드가 RS-485 로 내보낸다. `PelcoDPTZActuator` 는 한 줄도
바뀌지 않았다.

프레임 (7 byte):

```
[sync=0xFF | addr | cmd1 | cmd2 | data1 | data2 | checksum]
```

- `cmd2` 는 방향 비트를 OR 한 값이다 (`PAN_RIGHT=0x02`, `PAN_LEFT=0x04`, `TILT_UP=0x08`,
  `TILT_DOWN=0x10`, `ZOOM_TELE=0x20`, `ZOOM_WIDE=0x40`).
- `data1/data2` 는 pan/tilt 속도다 (0..0x3F).
- checksum 은 sum(addr..data2) mod 256 이다.

프레임은 순수 함수 2개, `build_pelco_d_frame()` 과 `pan_tilt_cmd()` 로 만들고
`PelcoDPTZActuator` 가 SerialWriter 로 내보낸다. 줌은 방향만 보낸다. 별도의
`ZOOM SPEED` set 명령은 아직 필요 없다.

### 자동 vs 수동 (옵션 B)

`bd-control` 이 **시리얼 유일 owner** 다. 운영자 UI 의 수동 명령은 `bd-api` 가
`control.command.manual` (ZMQ PUB) 로 발행하고, `ControlPipeline._handle_manual()` 이
같은 스레드에서 순차 처리한다. 그래서 시리얼 충돌은 0 이다.

`runtime_state.ptz_auto_mode` KV 가 `auto` 일 때만 policy 가 정책 명령을 낸다.
`manual` 로 전환되면 pipeline 은 자동 추적을 건너뛰고 `_last_target_ts` 도 갱신하지
않는다. 그래서 `_maybe_safe_state` 도 방해하지 않는다.

---

## Laser

구현은 3-tier 다.

| 구현 | 용도 | 트리거 경로 |
|---|---|---|
| `HwLinkLaserActuator` | **운영 권장** | bd_hwlink → Mega D8 (Timer4 ~490 Hz PWM) · v1.1: 제어보드 LEDC 1 kHz |
| `GPIOPWMLaserActuator` | Jetson 40-pin 직접 PWM 대체 | Jetson.GPIO PWM 채널 |
| `MockLaserActuator` | 단위 테스트 (결정론) | 인메모리 history |

`LaserActuator` Protocol (요약):

```python
class LaserActuator(Protocol):
    def set_pwm(self, value: int) -> None: ...   # 0..255
    def on(self) -> None: ...
    def off(self) -> None: ...
    def blink(self, on_ms: int, off_ms: int, cycles: int) -> None: ...
    def close(self) -> None: ...
```

### HwLinkLaserActuator (권장 경로)

Jetson 이 USB-CDC 로 Mega 펌웨어에 `CMD_SET_LASER` 를 보내면, 펌웨어가
`analogWrite(D8, duty)` 로 하드웨어 driver 를 직접 PWM 구동한다. 릴레이는 쓰지 않고,
constant-current driver 가 duty 를 받아 전류를 제어한다 (2026-07-10 결정).

- `default_duty` — init 때 지정하고 기본값은 255 다. `on()` 과 `blink()` 가 이 값을 쓴다.
- `set_default_duty(value)` — UI 슬라이더가 조정하는 duty 다. HwLink 만 지원하고
  mock/gpio 는 건너뛴다.
- `reset_on_init=True` — Mega 는 부팅 직후 호스트 명령이 도착하지 않아 emergency 에
  들어가 있을 수 있다. 그래서 첫 `emergency_reset` 을 조용히 시도하고 실패는 무시한다.

### Jetson keepalive (2 s)

Mega 펌웨어는 `CMD_SET_LASER on` 을 `LASER_KEEPALIVE_TIMEOUT_MS=2000ms` 안에
재확인받지 못하면 레이저를 스스로 끈다. Jetson 이 hang 되거나 재기동할 때 레이저가
방치되는 회귀를 막기 위한 것이다 (2026-07-11). `ControlPipeline._maybe_laser_keepalive()`
는 `_last_laser>0` 인 동안 1 초마다 `laser.on()` 을 재발송해 2 초 창을 유지한다.

주의:

- 재발송은 `set_pwm(self._last_laser)` 가 아니라 `laser.on()` 으로 한다. 전자는 duty 가
  policy 결정값 (255) 으로 나가 UI 슬라이더 값과 요동친다. `on()` 은 actuator 내부에서
  `_default_duty` 를 쓴다.
- blink 진행 중에는 keepalive 를 건너뛴다. actuator 자체 thread 가 (on_ms+off_ms)
  주기마다 보내고 있고, keepalive 가 이중으로 발동하면 blink 패턴을 CW on 으로
  덮어쓰기 때문이다.

---

## Blink 모드 (2026-07-24)

새(bird) 는 움직이는 자극에 더 반응한다. 정적인 CW(continuous wave) 보다 on/off 를
반복하는 광점이 회피 반응을 유도하는 데 유리하다. blink 모드는 이 효과를 위한
**자극 강화** 이지 안전 완화가 아니다.

### 안전 등급

IEC 60825-1 등급은 **피크 출력** 기준으로 산정된다. blink 는 duty 를 시간축으로
쪼갤 뿐 피크 출력을 낮추지 않으므로 CW 와 등급이 같다. 즉 이 기능은 "성능 개선" 이지
"안전 완화 대체" 가 아니다.

### 파라미터 (KV)

| KV | default | clamp | 비고 |
|---|---|---|---|
| `laser.fire_mode` | `cw` | `cw` \| `blink` | 그 외 값은 cw fallback |
| `laser.blink_on_ms` | 200 | 50..1000 | 광점 노출 시간 |
| `laser.blink_off_ms` | 200 | 50..**1500** | Mega keepalive(2 s) 안전 마진 |
| `laser.blink_cycles` | 5 | 1..20 | 1회 발동 시 반복 횟수 |

`off_ms` 상한 1500 은 물리적으로 강제된다 (`BLINK_OFF_MS_MAX`). off 구간이 keepalive
창(2000ms) 을 넘으면 펌웨어의 자율 off 가 개입해 blink pattern 이 CW off 로 덮이고,
원치 않는 동작이 된다. 상한 clamp 로 이 회귀를 막는다.

### 실행 모델

- `HwLinkLaserActuator.blink()` 는 **비차단** 이다. background thread 가 사이클마다
  `self._send(True, duty)`, `wait(on_ms)`, `self._send(False, 0)`, `wait(off_ms)` 를
  차례로 실행한다.
- 종료 상태는 **항상 OFF** 다. 마지막 사이클이 on 이어도 finally 에서 최종 off 를
  확정한다.
- `on()` / `off()` / `set_pwm()` 이 호출되면 `_stop_blink()` 로 진행 중인 blink 를 즉시
  중단한다. target 을 재획득하면 이렇게 preempt 된다.
- Manual 경로에서는 blink 를 발동하지 않는다. 사용자가 직접 조작할 때는 예측 가능한
  CW 를 유지한다.

### 모드 스위치

운영자 UI 의 드롭다운에서 `cw` / `blink` 를 고른다. `_refresh_tuning()` 이 target 마다
KV 를 읽어 반영한다. 시연 중에 잘 안 맞으면 즉시 CW 로 되돌릴 수 있다.

---

## Cooldown (min_on_sec hold)

트랙이 짧게 끊겼다 재획득되면 policy 는 `laser_pwm=0 → 255` 를 왕복 발행할 수 있다.
그러면 실제 광학에서는 원치 않는 blink 가 생기고 새에게도 자극이 불분명해진다.
`laser.min_on_sec` KV (0..10 s, default 2.0) 로, 한 번 켜진 뒤 그 시간 안에는 off 를
억제한다.

```python
if (target_pwm == 0 and self._last_laser > 0
        and reason != "laser_manual_toggle"
        and self._laser_min_on_sec > 0):
    elapsed = time.monotonic() - self._laser_on_since
    if elapsed < self._laser_min_on_sec:
        target_pwm = self._last_laser  # hold — off 무시
```

- reason 이 `laser_manual_toggle` 이면 hold 를 무시한다. 사용자 UI 조작은 즉시 반영한다.
- hold 가 0 이면 비활성이다 (즉시 반영).

---

## Laser Manual 모드

`laser_auto_mode="manual"` 이면 policy 결정을 override 한다.

- `manual + on` 이면 `laser_pwm = 255` 다. 실제 duty 는 `_default_duty` (UI 슬라이더 값) 다.
- `manual + off` 이면 `laser_pwm = 0` 이다.
- `auto` 이면 policy 결정을 따른다.

`_maybe_apply_laser_manual()` 이 poll timeout(100 ms) 마다 KV 변화를 감지한다. 그래서
다음 감지 이벤트를 기다리지 않고 최대 100 ms 안에 레이저로 나간다. `manual → auto`
전환 순간에는 안전 OFF 를 내고 (edge-triggered), 다음 target 이 감지되면 policy 가
다시 결정한다.

주의: `auto → auto` 가 이어지는 동안에는 no-op 이어야 한다. 그렇지 않으면 100 ms 마다
off 를 시도해 policy 의 on 과 충돌하고, blink 회귀가 된다. 이전 mode 와 pwm 을 함께
검사해 edge 만 반영한다.

---

## 종료 시 safe state

`ControlPipeline.close()` 는 종료 순간 `_apply(policy.safe_state())` 로 pan/tilt=0 과
laser=0 을 명시적으로 발행한다. 이전에는 actuator 직접 호출
(`self._ptz.stop / self._laser.off`) 만 있어서, 하드웨어에는 나가지만 CommandLog PUB 는
나가지 않았다.

그 결과 배포 재시작 때 OFF 흔적이 DB 에 남지 않았고, 다음 target 이 ON 을 발행했다.
DB 로만 보면 두 ON 이 OFF 없이 연속된 것처럼 보이는 회귀였다 (2026-07-01 관측).
이제 `SAFE_STATE` 도 CommandLog 로 발행한다.

---

## CommandLog 스키마 요약

recorder 와 api 가 SUB 한다. SQLite `command_log` 테이블에 적재된다.

- `command_type`: `PTZ_MOVE` / `PTZ_STOP` / `ZOOM_MOVE` / `LASER_ON` / `LASER_OFF` /
  `LASER_PWM` / `LASER_BLINK` / `SAFE_STATE`
- `command_ts_ns` / `execution_ts_ns` — wall-clock 이다. recorder 는 이 값을 override
  하지 않는다. 2026-07-01 회귀 조치다. 이전에는 recorder handler 가 자기 실행 시점으로
  덮어써 ZMQ backlog 만큼 밀렸다.
- `response_time_ms` = (execution_ts_ns - command_ts_ns) / 1e6
- `pwm_value` (레이저 관련), `target_x/y` (PTZ 관련), `track_id` (event 연결)
- `error` — actuator 예외 문자열이다. 시리얼이 두절되어도 pipeline 은 계속 동작하고
  로그만 남긴다.

---

## v1.1 — 제어보드 교체 뒤 바뀐 것

펌웨어 쪽은 [`../firmware/esp32s3-ctrl.md`](../firmware/esp32s3-ctrl.md). 여기는
호스트(bd-control)에서 달라진 것만 적는다.

### 시리얼 장치가 하나가 됐다

v1.0 은 PTZ 용 RS-485 와 MCU 용 USB-CDC 를 따로 열었다. v1.1 은 제어보드 링크
하나다. 스텝모터·레이저·PTZ 가 같은 hwlink 클라이언트를 공유하고, 클라이언트 안의
락이 요청-응답을 직렬화한다. "시리얼 유일 owner" 원칙은 장치가 줄어 더 단순해졌다.

부작용도 있다. PTZ 프레임이 이제 ACK 를 받는 요청이 됐다. write-only 였던 v1.0 과
달리 보드가 응답하지 않으면 PTZ 호출이 타임아웃까지 기다린다. 그래서 전송 유실을
세어, 5 회 연속이면 프로세스를 끝내고 컨테이너 재시작 정책에 넘긴다.

### 레이저 — 호스트는 "클수록 밝다" 만 안다

보드의 출력 회로는 반전(LOW = 켜짐)이고 PWM 은 LEDC 1 kHz 다. 반전은 펌웨어가
처리한다. 호스트의 `HwLinkLaserActuator`, keepalive, blink, cooldown, manual 은 그대로다.

현장에서 "수동 ON 인데 안 켜진다" 는 문의가 있었다. 순서대로 본 것:

1. KV 의 `laser.pwm` 과 수동 상태 — 설정이 들어갔는가.
2. 보드가 보고하는 `laser_duty` — 명령이 보드까지 갔는가.
3. 둘 다 맞으면 출력 경로는 정상이다. 남은 것은 밝기다.

실제 원인은 3 번이었다. 낮은 duty 는 낮에 거의 보이지 않는다. 잠금은 어느 층에도
없었다. 이 과정에서 눈으로 본 두 번의 결과만으로 "최대 duty 에서만 켜진다" 고
단정했다가 틀렸다. 회로 동작을 관찰 두 번으로 결론짓지 않는다.

### 보드 상태 폴링

`ControlPipeline` 이 1 초마다 `GET_STATUS` 를 보내 결과를 KV `mcu.status` 에 쓴다.
실패도 기록한다 (`error` 필드). bd-api 는 이 KV 를 읽어 대시보드에 낸다. 시리얼을
여는 프로세스를 늘리지 않고 보드 상태를 UI 까지 올리는 방법이다.

### 스텝모터 조그와 AF

`StepperActuator` Protocol 뒤에 `HwLinkStepperActuator` 가 있다. 대시보드의 조그
버튼과 AF 가 같은 경로를 쓴다. AF 는 [`autofocus.md`](./autofocus.md).

AF 는 수십 초가 걸리는 긴 동작이라 도중에 중단 요청을 받을 수 있게 했다
(`AfAborted`). 진행 상태와 중단 사유는 KV `af.status` 로 나간다.

### 안전 계층은 한 겹 더

| 층 | v1.0 | v1.1 |
|---|---|---|
| 호스트 종료 시 safe state | 있음 | 있음 |
| 펌웨어 레이저 keepalive (2 s) | 있음 | 있음 |
| 펌웨어 전체 워치독 (30 s) | 있음 | 있음 (PTZ 정지 포함) |
| 펌웨어 PTZ dead-man (20 s) | **없음** | 있음 |
| 끝단 스위치 | 닿으면 즉시 정지 | 즉시 정지 + 이탈 실패·반대편 감지·최대 이동량 초과 시 fault → 비상 |

---

## Speaker (천적음)

> **v1.1.** 종별 천적음 재생은 bd-api 의 AudioBridge 가 맡았다. 탐지된 종을 천적음에
> 매핑하는 규칙과 재생 조건은 [`audio.md`](./audio.md) 6 절에 있다. 이 절은 v1.0
> 시점의 control 쪽 스피커 구동 기록이다.

`SpeakerActuator` 는 subprocess `aplay -q` (기본) 로 wav 를 재생한다. v1.0 때는
detection.species 를 predator sound 에 매핑해 재생하는 것을 다음 작업으로 적어 두었다.
매핑 소스는 ontology yaml 의 `species[i].predator_sound` 필드다 (`bird_alert_crow.mp3` 등).

- 동시 재생은 없다. 새 재생 요청이 오면 이전 subprocess 를 terminate 하고 새로 시작한다.
- `terminate_grace_sec=0.5` — SIGTERM 뒤의 유예 시간이다. 이를 넘기면 SIGKILL 한다.
- ALSA `dsnoop` PCM 으로 마이크와 카드를 공유한다. bd-audio 와의 device 경합을 피하기
  위한 것이다.
