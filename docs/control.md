# bd-control — perception → policy → actuator

`bd-control` 은 8-프로세스 파이프라인의 마지막 실행 계층이다.
`bd-perception` 이 발행하는 `perception.target` (ZMQ SUB) 을 받아 policy 에 통과
시키고, 그 결정을 그대로 PTZ (Pelco-D over RS-485) · 레이저 (Mega D8 PWM) ·
스피커(subprocess) 로 밀어낸다. 모든 명령은 `control.command` (CommandLog) 로
다시 발행되어 recorder 가 SQLite 에 정량 로그로 적재한다.

> **v1.1 (2026-11).** 제어 MCU 가 Arduino Mega 에서 ESP32-S3 제어보드로 바뀌었다.
> 본문의 "Mega" 는 v1.0 시점 기록이고, policy · keepalive · blink · cooldown · manual
> 규칙은 그대로 유효하다. 바뀐 것은 문서 끝의
> [v1.1 절](#v11--제어보드-교체-뒤-바뀐-것) 에 모았다.

원 저장소 대응:
- `apps/control/src/bd_control/pipeline.py` — SUB → policy → actuator dispatch
- `apps/control/src/bd_control/policy.py` — ControlPolicy / ControlDecision
- `apps/control/src/bd_control/actuators/` — Protocol + 각 구현

---

## 데이터 흐름

```
        perception.target (TargetEvent)
                    │
                    ▼
        ┌───────────────────────────┐
        │ ControlPipeline.run()     │
        │  ├─ _refresh_tuning()     │  runtime_state KV 조회 (WAL 무부담)
        │  ├─ _is_auto_mode()       │  ptz_auto_mode / laser_auto_mode
        │  ├─ policy.decide()       │  deadzone / smoothing / laser_pwm
        │  ├─ _maybe_override_laser │  laser manual override
        │  └─ _apply()              │  actuator dispatch + CommandLog PUB
        └───────────────────────────┘
                    │
        ┌───────────┴────────────┬───────────────┐
        ▼                        ▼               ▼
   PTZActuator            LaserActuator     SpeakerActuator
   (Pelco-D/RS-485)       (Mega/Jetson PWM) (aplay subprocess)
```

경계 원칙:
- pipeline 은 **얇다**. policy 결정 + actuator 위임 + 명령 로그 PUB. 자체 정책 없음.
- actuator 는 **Protocol 로만** pipeline 이 알며, 실 하드웨어 / Mock / Jetson GPIO /
  Mega 위임을 자유 교체.
- KV 정책 (`ptz_auto_mode` / `laser_auto_mode` / `laser.pwm` / `laser.fire_mode`) 는
  운영자 UI 가 SQLite `runtime_state` 에 쓰고 pipeline 이 매 target 시 read.
  polling 없이 100 ms poll timeout 마다 laser manual 만 즉시 반영.

---

## PTZ (Pelco-D)

레거시 돔 카메라(RS-485) 호환을 위해 Pelco-D 프로토콜을 유지한다. USB-RS485
동글에 pyserial 로 직결하며 응답이 없는 write-only 링크라 `SerialWriter` Protocol
로 추상화한다 (`base.py`).

v1.1: 이 추상화 덕에 PTZ 경로 교체가 writer 하나였다. `PySerialWriter` (직결) 옆에
`HwLinkSerialWriter` 를 두었고, 이 writer 는 같은 7 바이트 프레임을 hwlink `PTZ_RAW`
로 싸서 제어보드에 보낸다. 보드가 RS-485 로 내보낸다. `PelcoDPTZActuator` 는 한 줄도
바뀌지 않았다.

프레임 (7 byte):

```
[sync=0xFF | addr | cmd1 | cmd2 | data1 | data2 | checksum]
```

- `cmd2` 는 방향 비트 OR (`PAN_RIGHT=0x02`, `PAN_LEFT=0x04`, `TILT_UP=0x08`,
  `TILT_DOWN=0x10`, `ZOOM_TELE=0x20`, `ZOOM_WIDE=0x40`)
- `data1/data2` = pan/tilt 속도 (0..0x3F)
- checksum = sum(addr..data2) mod 256

`build_pelco_d_frame()` + `pan_tilt_cmd()` 순수 함수 2개로 프레임을 만들고
`PelcoDPTZActuator` 가 SerialWriter 로 밀어낸다. Zoom 은 direction 만 (별도
`ZOOM SPEED` set 명령은 아직 필요 없음).

### 자동 vs 수동 (옵션 B)

`bd-control` 이 **시리얼 유일 owner**. 운영자 UI 의 수동 명령은 `bd-api` 가
`control.command.manual` (ZMQ PUB) 로 발행하고 `ControlPipeline._handle_manual()`
이 같은 스레드에서 순차 처리한다. → 시리얼 충돌 0.

`runtime_state.ptz_auto_mode` KV 가 `auto` 일 때만 policy 가 정책 명령을 낸다.
`manual` 로 토글되면 pipeline 은 자동 추적을 건너뛰고 `_last_target_ts` 도
갱신하지 않는다 → `_maybe_safe_state` 도 방해하지 않음.

---

## Laser

3-tier 구현:

| 구현 | 용도 | 트리거 경로 |
|---|---|---|
| `HwLinkLaserActuator` | **운영 권장** | bd_hwlink → Mega D8 (Timer2 ~490 Hz PWM) · v1.1: 제어보드 LEDC 1 kHz |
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

Jetson → USB-CDC → Mega firmware `CMD_SET_LASER` → `analogWrite(D8, duty)` 로
하드웨어 driver 를 직접 PWM. 릴레이 없이 constant-current driver 가 duty 를 받아
전류 제어 (2026-07-10 결정).

- `default_duty` (init 시 지정, 기본 255) — `on()` / `blink()` 시 이 값 사용
- `set_default_duty(value)` — UI 슬라이더가 조정하는 duty. HwLink 만 지원 (mock/gpio skip)
- `reset_on_init=True` — Mega 부팅 직후 host 명령 미도착으로 emergency 진입해
  있을 수 있어 첫 `emergency_reset` 조용히 시도 (실패 무시)

### Jetson keepalive (2 s)

Mega firmware 는 `CMD_SET_LASER on` 을 `LASER_KEEPALIVE_TIMEOUT_MS=2000ms` 안에
재확인 받지 못하면 laser 를 자율 off 한다 (Jetson hang/재기동 시 방치 회귀 방지,
2026-07-11). `ControlPipeline._maybe_laser_keepalive()` 가 `_last_laser>0` 일 때
매 1 초 `laser.on()` 재발송 → 2 초 창 유지.

주의:
- 재발송은 `set_pwm(self._last_laser)` 가 아니라 `laser.on()`. 전자는 duty 값이
  policy 결정 (255) 로 나가 UI 슬라이더값과 요동. `on()` 은 actuator 내부에서
  `_default_duty` 사용.
- blink 진행 중이면 actuator 자체 thread 가 매 (on_ms+off_ms) 주기로 send —
  keepalive 이중 발동이 blink 패턴을 CW on 으로 덮어쓰므로 skip.

---

## Blink 모드 (2026-07-24)

새(bird) 는 움직이는 자극에 더 반응한다. 정적 CW(continuous wave) 대비 반복
on/off 광점이 회피 반응 유도에 유리하다. blink 모드는 이 효과를 위한 **자극 강화**
이지 안전 완화가 아니다.

### 안전 등급

IEC 60825-1 등급은 **피크 출력** 기준으로 산정된다. blink 는 duty 를 시간축으로
쪼갤 뿐 피크 출력을 낮추지 않으므로 CW 와 등급이 동일하다. 즉 이 기능은
"성능 개선" 이지 "안전 완화 대체" 가 아니다.

### 파라미터 (KV)

| KV | default | clamp | 비고 |
|---|---|---|---|
| `laser.fire_mode` | `cw` | `cw` \| `blink` | 그 외 값은 cw fallback |
| `laser.blink_on_ms` | 200 | 50..1000 | 광점 노출 시간 |
| `laser.blink_off_ms` | 200 | 50..**1500** | Mega keepalive(2 s) 안전 마진 |
| `laser.blink_cycles` | 5 | 1..20 | 1회 발동 시 반복 횟수 |

`off_ms` 상한 1500 은 물리적으로 강제된다 (`BLINK_OFF_MS_MAX`). off 구간이
keepalive 창(2000ms) 을 넘으면 firmware 자율 off 가 개입해 blink pattern 이
CW off 로 덮여 원치 않는 동작. 상한 clamp 로 회귀 방지.

### 실행 모델

- `HwLinkLaserActuator.blink()` 는 **비차단**. background thread 가 매 사이클마다
  `self._send(True, duty) → wait(on_ms) → self._send(False, 0) → wait(off_ms)`.
- 종료 상태는 **항상 OFF**. 마지막 사이클이 on 이어도 finally 로 최종 off 확정.
- `on()` / `off()` / `set_pwm()` 호출 시 `_stop_blink()` 로 진행 중 blink 를 즉시
  중단 (target 재획득 시 preempt).
- Manual 경로에서는 blink 를 발동하지 않음 — 사용자 직접 조작은 예측 가능한 CW 유지.

### 모드 스위치

운영자 UI 에서 dropdown 으로 `cw` / `blink` 를 선택. `_refresh_tuning()` 이 매
target 마다 KV 를 읽어 반영. 시연 중 잘 안 맞으면 즉시 CW 로 되돌릴 수 있다.

---

## Cooldown (min_on_sec hold)

Track 이 짧게 끊겼다 재획득되면 policy 는 `laser_pwm=0 → 255` 를 왕복 발행할 수
있다. 실 광학 상 원치 않는 blink 가 발생하고 새에게도 자극이 불분명하다.
`laser.min_on_sec` KV (0..10 s, default 2.0) 로 한 번 켜진 뒤 그 시간 안엔 off 를
억제한다.

```python
if (target_pwm == 0 and self._last_laser > 0
        and reason != "laser_manual_toggle"
        and self._laser_min_on_sec > 0):
    elapsed = time.monotonic() - self._laser_on_since
    if elapsed < self._laser_min_on_sec:
        target_pwm = self._last_laser  # hold — off 무시
```

- `laser_manual_toggle` reason 은 hold 무시 (사용자 UI 즉시 반영)
- hold 0 이면 비활성 (즉시 반영)

---

## Laser Manual 모드

`laser_auto_mode="manual"` 이면 policy 결정을 override 한다:

- `manual + on` → `laser_pwm = 255` (실 duty 는 `_default_duty`, UI 슬라이더 값)
- `manual + off` → `laser_pwm = 0`
- `auto` → policy 결정 존중

`_maybe_apply_laser_manual()` 이 poll timeout(100 ms) 마다 KV 변화를 감지 → 다음
감지 이벤트를 기다리지 않고 최대 100 ms 안에 laser 로 나감. `manual → auto` 전환
순간에는 안전 OFF (edge-triggered) 후 다음 target 감지 시 policy 재결정.

주의: `auto → auto` 지속 시 no-op 이어야 한다. 그렇지 않으면 100 ms 마다 off 를
시도해 policy on 과 충돌 → blink 회귀. 이전 mode 와 pwm 을 함께 검사해 edge 만 반영.

---

## 종료 시 safe state

`ControlPipeline.close()` 는 종료 순간 `_apply(policy.safe_state())` 로 명시 pan/tilt=0
+ laser=0 을 발행한다. 이전에는 actuator 직접 호출 (`self._ptz.stop / self._laser.off`)
만 있어 하드웨어에는 나가지만 CommandLog PUB 가 안 나갔다. 결과: 배포 재시작 시
OFF 흔적이 DB 에 안 남고 다음 target 이 ON 을 발행 → DB 로만 보면 두 ON 이 OFF
없이 연속된 것처럼 보이는 회귀 (2026-07-01 관측). 이제 `SAFE_STATE` 도 CommandLog
로 발행.

---

## CommandLog 스키마 요약

recorder / api 가 SUB. SQLite `command_log` 테이블에 적재.

- `command_type`: `PTZ_MOVE` / `PTZ_STOP` / `ZOOM_MOVE` / `LASER_ON` / `LASER_OFF` /
  `LASER_PWM` / `LASER_BLINK` / `SAFE_STATE`
- `command_ts_ns` / `execution_ts_ns` — wall-clock. recorder 가 override 하지 않음
  (2026-07-01 회귀 fix: 이전엔 recorder handler 자기 실행 시점으로 덮어써 ZMQ
  backlog 만큼 밀림)
- `response_time_ms` = (execution_ts_ns - command_ts_ns) / 1e6
- `pwm_value` (laser 관련), `target_x/y` (PTZ 관련), `track_id` (event 연결)
- `error` — actuator 예외 문자열. 시리얼 두절도 pipeline 은 계속 동작 (로그만)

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

`SpeakerActuator` 는 subprocess `aplay -q` (기본) 로 wav 재생. 다음 세션의 진입점:
detection.species → predator sound 매핑 → 재생. ontology yaml 의
`species[i].predator_sound` 필드가 매핑 소스 (`bird_alert_crow.mp3` 등).

- 동시 재생 없음. 새 재생 요청 시 이전 subprocess terminate → 새 시작.
- `terminate_grace_sec=0.5` — SIGTERM 후 유예. 초과 시 SIGKILL.
- ALSA `dsnoop` PCM 으로 마이크와 카드 공유 (bd-audio 와 device 경합 회피).
