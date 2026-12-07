# bd-mega-stepper (Arduino Mega 2560 펌웨어)

> **v1.1 (2026-11): 이 문서는 이전 리그의 기록이다.** 운영 보드는 2026-10 에
> ESP32-S3 제어보드로 바뀌었다. 현행 펌웨어는 [`esp32s3-ctrl.md`](./esp32s3-ctrl.md).
> 프레임 규약, 2 초 레이저 keepalive, 30 초 워치독, 비상 상태 모델은 이 문서의 것을
> 그대로 이어받았으므로 설계 근거로는 여전히 유효하다.

Jetson Orin Nano 에서 **하드 리얼타임 책임** 과 **fail-safe 액추에이터** 만 분리한
Arduino Mega 2560 펌웨어. Jetson 이 hang / 재기동 / 빌드 중이라도 laser 방치,
스텝모터 과주행, endstop 미검지 같은 물리적 사고를 firmware 가 자율 차단한다.

- Legacy 저장소 대응: `firmware/mega-stepper/src/main.cpp`, `proto.h`, `stepper.h`,
  `as5600.h`, `tca9548.h`, `platformio.ini`.

## 왜 Mega + Jetson 조합인가

| 특성 | Mega 담당 | Jetson 담당 |
|---|---|---|
| 결정성 | STEP 펄스 μs, watchdog | 감지 / 정책 (best-effort) |
| Fail-safe | 통신 두절 시 자율 stop / laser off | 통신 살아있을 때만 명령 |
| 5V logic | driver / endstop 직접 (레벨 시프터 불필요) | 3.3V (필요 시 레벨 시프터) |
| 개발 사이클 | 펌웨어 flash 후 안정 | 재빌드 잦음 |

리눅스 GPIO/sysfs 는 μs 결정성이 없다. 사용자 프로세스가 preempt 되면 STEP 펄스
간격이 튀어 줌 정밀도가 저하되고 endstop 검지가 늦어진다. 이 책임만 Mega 로
넘긴다.

Mega 결정 이력:

- 2026-05-22: legacy Arduino Mega 폐기, RP2040 전환 결정
- 2026-05-24: RP2040 펌웨어 506줄 작성 (PIO STEP pulse, USB-CDC)
- 2026-06-04: **Mega 로 회귀** — 책임이 stepper / endstop / watchdog / laser 로 좁아져
  Mega SW timer 정밀도 충분. 사용자 익숙도 우위 (개발/디버깅/교체 비용 낮음).
- 2026-10: **ESP32-S3 제어보드로 전환** — 협력 하드웨어 팀이 스텝모터 2축·끝단 스위치·
  레이저 출력·RS-485 를 한 장에 올린 보드를 만들었다. 브레드보드 결선을 없애는 것이
  목적이었고, MCU 종류는 그 보드를 따랐다. 호스트 프레임 규약은 유지했다.

## 책임 (Single Responsibility)

1. **줌·포커스 스텝모터 STEP/DIR 펄스** (SW timer μs, 결정성)
2. **엔드스탑 4채널 즉시 정지** (active-LOW INPUT_PULLUP)
3. **Jetson heartbeat watchdog** (30 s 미수신 시 emergency)
4. **Laser 릴레이 대체 PWM** (D8 Timer2 ~490 Hz, active-high/low 매크로 지원)
5. **Laser keepalive watchdog** (2 s, fail-safe off)
6. (옵션) AS5600 절대 각도 encoder polling (lost step 진단, 자동 보정 안 함)

나머지 (PTZ RS-485, LED, 부저, 오디오, 카메라) 는 모두 Jetson 에서 직접 처리한다.

## 프로토콜 (USB-CDC 바이너리)

`packages/hwlink/src/bd_hwlink/protocol.py` 와 wire-level 동기. 헤더 8 byte + payload
0..255 byte.

```
[0] sync    = 0xA5
[1] cmd     = Cmd | Resp
[2] seq_lo  ┐  u16 LE
[3] seq_hi  ┘
[4] len     = payload 길이
[5] flags   = 예약 (0)
[6] crc8_h  = CRC-8/CCITT of bytes [0..5]
[7] crc8_p  = CRC-8/CCITT of payload (payload 없으면 0)
[8..] payload
```

CRC-8/CCITT: poly=0x07, init=0x00, no reflect, xorout=0x00.

Cmd:

| 값 | 이름 | payload | 설명 |
|---|---|---|---|
| 0x01 | `CMD_PING` | — | Jetson heartbeat → `RESP_PONG` |
| 0x10 | `CMD_STEP_MOVE` | `StepMovePayload` (6 byte) | axis / dir / steps / speed_hz |
| 0x11 | `CMD_STOP_ALL` | — | 모든 축 즉시 정지 |
| 0x20 | `CMD_GET_STATUS` | — | `RESP_STATUS` (emergency + pos) |
| 0x30 | `CMD_EMERGENCY_STOP` | — | 수동 비상정지 |
| 0x31 | `CMD_EMERGENCY_RESET` | — | 비상정지 해제 + laser 강제 off |
| 0x40 | `CMD_SET_LASER` | 1 or 2 byte | on/off (+ optional duty) |

Resp:

| 값 | 이름 | 설명 |
|---|---|---|
| 0x81 | `RESP_ACK` | 명령 수용 |
| 0x82 | `RESP_STATUS` | `[emergency, zoom_pos(i32 LE), focus_pos(i32 LE)]` |
| 0x83 | `RESP_ENDSTOP_HIT` | **비요청 이벤트** (seq=0), payload: axis |
| 0x84 | `RESP_POSITION` | 예약 |
| 0xE0 | `RESP_ERROR` | payload: `ErrorCode` 1 byte |
| 0x8F | `RESP_PONG` | PING 응답 |

Error:

- `0x01 ERR_BAD_PAYLOAD`
- `0x02 ERR_EMERGENCY` — emergency 상태에서 laser on / STEP_MOVE 시도
- `0x03 ERR_BAD_AXIS`
- `0xFF ERR_UNKNOWN_CMD`

수신부는 re-sync 안전 파서: SYNC 아니면 SYNC 만날 때까지 skip, 헤더 CRC 깨지면
1 byte skip, payload 부족하면 다음 read 대기.

## CMD_SET_LASER 상세

payload:

- **len 1** (backward compat): `[on/off]` — on=full duty(255), off=0
- **len 2**: `[on/off, duty(0..255)]` — on=duty write, off=0

Firmware:

```cpp
case CMD_SET_LASER: {
  if (r.payload_len < 1 || r.payload_len > 2) {
    send_error(r.seq, ERR_BAD_PAYLOAD);
    return;
  }
  // emergency 상태에선 레이저 발동 거부 (실제 위험 회피)
  if (g_emergency && r.payload[0] != 0) {
    send_error(r.seq, ERR_EMERGENCY);
    return;
  }
  uint8_t duty = 0;
  if (r.payload[0] != 0) {
    duty = (r.payload_len >= 2) ? r.payload[1] : 255;
    // laser keepalive — on 명령마다 timestamp 갱신.
    g_last_laser_on_ms = millis();
    g_laser_on = true;
    g_laser_last_duty = duty;
  } else {
    g_laser_on = false;
    g_laser_last_duty = 0;
  }
  laser_write(duty);
  send_ack(r.seq);
  return;
}
```

PWM 출력 (Timer2 ~490 Hz base):

```cpp
constexpr uint8_t PIN_LASER = 8;

// PWM duty 를 driver 극성에 맞춰 반전 (active-low driver 지원).
static inline void laser_write(uint8_t duty) {
#ifdef BD_LASER_PWM_INVERT
  analogWrite(PIN_LASER, 255 - duty);
#else
  analogWrite(PIN_LASER, duty);
#endif
}
```

- `BD_LASER_PWM_INVERT` 매크로로 active-low driver 극성 반전 (컴파일 flag).
- D8 = Mega Timer2 OC2A. `analogWrite` base ~490 Hz. 새의 눈 flicker 인지 대역
  밖. Constant-current driver 가 PWM 을 받아 전류 제어 → 릴레이 불필요.

### 부팅 순간 안전

D8 은 default INPUT (하이임피던스). driver PWM 입력이 pull-up 이면 부팅 순간
laser 가 순간 ON 되는 회귀가 관측되었다 (2026-07-10 사용자 보고).

Fix:

```cpp
void setup() {
  // 최상단에서 OUTPUT + 극성별 명시 LOW/HIGH 로 driver OFF 확정.
  // analogWrite(0) 은 Timer2 초기화 지연으로 첫 수 μs 부정확 → digitalWrite 로 확실.
  pinMode(PIN_LASER, OUTPUT);
#ifdef BD_LASER_PWM_INVERT
  digitalWrite(PIN_LASER, HIGH);  // active-low driver: HIGH = OFF
#else
  digitalWrite(PIN_LASER, LOW);   // active-high driver: LOW = OFF
#endif
  ...
  laser_write(0);  // Timer2 상태와 pin 값을 정합
  ...
}
```

## LASER_KEEPALIVE_TIMEOUT_MS (2 s) 회귀 방어

**배경**: 2026-07-11. Jetson 이 빌드/재기동/hang 되면 SET_LASER on 을 발행한 뒤
후속 명령이 끊긴 상태로 laser 가 방치되는 회귀. 30 s heartbeat watchdog 은
너무 느슨해 laser 안전 창으로 부적합.

**정책**: host 가 `LASER_KEEPALIVE_TIMEOUT_MS = 2000` 이내에 `CMD_SET_LASER on` 을
재발송하지 않으면 firmware 가 laser 를 자율 off. host 가 회복해 다시 on 을 보내면
즉시 재점등 (기억은 유지 안 함 — host 가 원하는 duty 명시).

```cpp
constexpr uint32_t LASER_KEEPALIVE_TIMEOUT_MS = 2000;
static uint32_t g_last_laser_on_ms = 0;
static bool g_laser_on = false;
static uint8_t g_laser_last_duty = 0;

static void check_watchdog(uint32_t now_ms) {
  // 30 s heartbeat — 전체 통신 두절 감지
  bool timed_out = (now_ms - g_last_heartbeat_ms) > WATCHDOG_TIMEOUT_MS;
  if (timed_out && !g_emergency) {
    g_emergency = true;
    g_zoom.stop();
    g_focus.stop();
    // 통신 두절 시 laser 강제 OFF
    laser_write(0);
    g_laser_on = false;
    g_laser_last_duty = 0;
  }
  // Laser keepalive — 2 s. 30 s heartbeat 와 별개, laser 만 짧은 창.
  if (g_laser_on && (now_ms - g_last_laser_on_ms) > LASER_KEEPALIVE_TIMEOUT_MS) {
    laser_write(0);
    g_laser_on = false;
    g_laser_last_duty = 0;
  }
  ...
}
```

Jetson 측 (`bd-control`) 는 laser on 인 동안 매 1 s 마다 `laser.on()` 재발송으로
2 s 창을 유지한다 (`ControlPipeline._maybe_laser_keepalive`). blink 진행 중이면
actuator thread 가 이미 매 사이클마다 send 하므로 별도 keepalive 는 skip
(이중 발동이 blink pattern 을 CW on 으로 덮어쓰지 않도록).

## Emergency 상태

`CMD_EMERGENCY_STOP` 또는 30 s 이상 heartbeat 없으면 `g_emergency = true`. 이
상태에서는:

- `CMD_STEP_MOVE` → `RESP_ERROR ERR_EMERGENCY`
- `CMD_SET_LASER on` → `RESP_ERROR ERR_EMERGENCY` (off 는 허용, laser 물리적 off 는
  이미 watchdog 시점에 확정)
- `CMD_EMERGENCY_RESET` 로만 해제 (해제 시 laser 강제 off + duty 기억 초기화)

## 스텝모터 결정성 (`stepper.h`)

`AxisState.tick(now_us)` 가 `micros()` 기준으로 STEP 핀을 토글. 한 step = 2 toggle
(HIGH → LOW 완료 시점에 카운트). `interval_us = 1_000_000 / (2 * speed_hz)` 를
half-period 로 사용.

결정성의 핵심:

```cpp
if ((int32_t)(now_us - next_toggle_us) < 0) return false;  // 미래면 대기
// 도달 → toggle
next_toggle_us = now_us + interval_us;
```

- `now_us - next_toggle_us` 를 signed 로 비교 → u32 wrap 안전.
- USB-CDC interrupt 가 ms 단위로 지연시켜도 누적 오차 없음. `next_toggle_us` 만
  미래로 미뤄지는 self-correcting.

## Homing + AS5600

부팅 시 각 축 천천히 (200 Hz) MIN 방향 step → endstop hit 시 `position = 0`.
`BD_TEST_MODE` (default) 는 100 step 상한 (0.5 s per axis), prod 는 5000 step.

AS5600 (12-bit absolute encoder) + TCA9548A I2C mux 는 `-DBD_USE_ENCODER` 빌드
시에만 활성. homing 직후 raw 각도를 `g_encoder_offset` 에 저장 → 이후 lost step
진단 데이터 (자동 보정은 안 함, 운영자 결정).

## 핀 매핑 (Mega 2560)

| 신호 | 핀 | 비고 |
|---|---|---|
| ZOOM_STEP | D2 | DRV8825 STEP |
| ZOOM_DIR  | D3 | |
| ZOOM_EN   | D4 | active-LOW |
| FOCUS_STEP| D5 | |
| FOCUS_DIR | D6 | |
| FOCUS_EN  | D7 | |
| **LASER PWM** | **D8** | Timer2 OC2A ~490 Hz. `BD_LASER_PWM_INVERT` 매크로 |
| END_ZMIN  | D10 | INPUT_PULLUP, active-LOW |
| END_ZMAX  | D11 | |
| END_FMIN  | D12 | |
| END_FMAX  | D22 | 옛 D13 → LED_BUILTIN 충돌로 PORTA0 이동 |
| LED       | D13 (LED_BUILTIN) | 정상 1 Hz, emergency 10 Hz |
| JETSON_RST | D23 | 옛 D15 → Serial3 RX 충돌로 이동. 오픈콜렉터 트리거 (현재 비활성) |
| I2C SDA/SCL | D20 / D21 | TCA9548A → AS5600 × 2 (Zoom/Focus). `-DBD_USE_ENCODER` |
| **Serial (USB-CDC)** | D0/D1 (via ATmega16U2 or CH341) | **호스트 hwlink** (`/dev/ttyCH341USB0` 우선, fallback `/dev/ttyACM0`) |
| Serial1 | D19/D18 | 예비 (TMC2209 UART / 추가 MCU) |
| Serial2 | D17/D16 | 예비 |
| Serial3 | D15/D14 | 예비 (RS485 동글 등) |

Mega 하드웨어 UART 4채널 활용 여지 — 현재는 Serial (USB-CDC) 하나로 hwlink 전담.

## 빌드 / 업로드 (PlatformIO)

두 환경:

| env | 용도 | 특징 |
|---|---|---|
| `mega` (default) | 실장착 전 시연/검증 | `-DBD_TEST_MODE` (homing 100 step) |
| `mega-prod` | 실장착 후 배포 | test mode off (homing 5000 step) |
| `mega-encoder` | AS5600 결선 후 | `+ -DBD_USE_ENCODER` (I2C + 100 ms encoder polling) |

```bash
# AS5600 도착 전 (현재)
pio run -d firmware/mega-stepper -e mega
pio run -d firmware/mega-stepper -e mega -t upload

# AS5600 도착 + 결선 후
pio run -d firmware/mega-stepper -e mega-encoder -t upload

pio device monitor -d firmware/mega-stepper -b 115200
```

환경 전환 시 코드 변경 0 — `BD_USE_ENCODER` 빌드 flag 만 토글. AS5600 미연결
상태에서 `mega-encoder` 빌드 시 I2C scan 실패로 `g_encoder_present=false` runtime
fallback (안전).

## 관련 파일

- `firmware/mega-stepper/src/main.cpp` — setup / loop / dispatch / watchdog
- `firmware/mega-stepper/src/proto.h` — 프레임 파서·빌더 + CRC-8 + enum
- `firmware/mega-stepper/src/stepper.h` — `AxisState` (STEP 펄스 + endstop)
- `firmware/mega-stepper/src/as5600.h` — 12-bit absolute encoder driver
- `firmware/mega-stepper/src/tca9548.h` — I2C mux 채널 선택
- `firmware/mega-stepper/platformio.ini` — 3 환경 정의
