# esp32s3-ctrl (ESP32-S3 제어보드 펌웨어)

2026-10 부터 운영 보드는 Arduino Mega 리그가 아니라 **협력 하드웨어 팀이 만든
ESP32-S3 제어보드** 다. 브레드보드 결선이던 스텝모터 2축·끝단 스위치 4개·레이저 출력·
RS-485 가 한 장의 보드로 들어갔다. Mega 시절 기록은 [`README.md`](./README.md) 에
그대로 둔다.

- 원 저장소 대응: `firmware/esp32s3-ctrl/` (운영 펌웨어), `firmware/esp32s3-hwtest/`
  (공방 판별용 빌드), `packages/hwlink/` (호스트 프로토콜).
- 핀 번호는 보드 설계 측 자료라 이 문서에는 싣지 않는다.

---

## 무엇이 그대로이고 무엇이 바뀌었나

| 항목 | Mega 리그 (v1.0) | ESP32-S3 보드 (v1.1) |
|---|---|---|
| 호스트 링크 | USB-CDC, hwlink 바이너리 프레임 | 같음 (온보드 USB-UART 브리지, 115200) |
| 프레임 규약 | `PING / STEP_MOVE / STOP_ALL / GET_STATUS / EMERGENCY_* / SET_LASER` | 같음 + `PTZ_RAW`, `SET_OUTPUT2` |
| STATUS | 9 바이트 | 14 바이트 (앞 9 바이트는 Mega 와 호환) |
| 스텝모터 | STEP/DIR 드라이버 → 이후 4선 유니폴라 | 4선 유니폴라 2축, 2상 풀스텝 |
| 레이저 | Timer2 PWM (~490 Hz) | LEDC 1 kHz 8-bit, **반전 회로** (LOW = 켜짐) |
| PTZ | Jetson 시리얼 → RS-485 직결 | **보드가 중계** (`PTZ_RAW`) |
| 부팅 호밍 | 있음 | 없음 (상대 좌표, AF 가 매번 홈) |

호스트 코드가 거의 안 바뀐 이유는 프레임 규약을 유지했기 때문이다. `bd-control` 은
보드 종류를 모르고, 추가된 것은 PTZ 프레임을 hwlink 로 싸서 보내는 writer 하나다.

### 프레임 규약 (hwlink)

헤더 8 바이트에 payload 가 붙는다. 헤더와 payload 에 CRC 를 따로 둔다.

| offset | 필드 | 크기 | 비고 |
|---|---|---|---|
| 0 | sync | 1 | `0xA5` 고정 |
| 1 | cmd | 1 | 명령 또는 응답 코드 |
| 2~3 | seq | 2 | u16 little-endian. 응답이 같은 seq 를 돌려준다 |
| 4 | len | 1 | payload 길이 (0~255) |
| 5 | flags | 1 | 예약 |
| 6 | crc8_hdr | 1 | 0~5 바이트의 CRC-8/CCITT |
| 7 | crc8_pay | 1 | payload 의 CRC-8/CCITT (비면 0) |
| 8~ | payload | len | |

```python
# packages/hwlink/src/bd_hwlink/protocol.py (발췌)
class Cmd(IntEnum):
    """Jetson → MCU 명령 코드."""

    PING = 0x01
    STEP_MOVE = 0x10
    STOP_ALL = 0x11
    GET_STATUS = 0x20
    EMERGENCY_STOP = 0x30
    EMERGENCY_RESET = 0x31
    SET_LASER = 0x40        # payload=[on/off, duty(선택)]
    SET_OUTPUT2 = 0x41      # 보조 출력 on/off — ESP32-S3 보드만
    PTZ_RAW = 0x50          # payload 1..64 바이트를 보드가 RS-485 로 그대로 송신


class Resp(IntEnum):
    """MCU → Jetson 응답 코드."""

    ACK = 0x81
    STATUS = 0x82
    ENDSTOP_HIT = 0x83
    POSITION = 0x84
    ERROR = 0xE0
    PONG = 0x8F


def crc8(data: bytes | bytearray) -> int:
    """CRC-8/CCITT. 펌웨어 측 동일 구현 필수."""
    crc = 0
    for b in data:
        crc ^= b
        for _ in range(8):
            crc = ((crc << 1) ^ 0x07) & 0xFF if crc & 0x80 else (crc << 1) & 0xFF
    return crc


def encode(frame: Frame) -> bytes:
    """Frame → wire bytes."""
    plen = len(frame.payload)
    header = bytearray(
        [SYNC_BYTE, frame.cmd & 0xFF, frame.seq & 0xFF, (frame.seq >> 8) & 0xFF, plen, frame.flags & 0xFF]
    )
    header.append(crc8(header))
    header.append(crc8(frame.payload))
    return bytes(header) + bytes(frame.payload)
```

같은 enum 이 펌웨어 쪽 헤더에도 있다. 한쪽에만 명령을 더하면 다른 쪽은
`ERROR(UNKNOWN_CMD)` 를 돌려준다. Mega 펌웨어에 `SET_OUTPUT2` 를 보내면 그렇게 된다.

---

## 책임

1. **스텝모터 2축 (줌·포커스)** — 호스트가 준 스텝 수·속도로 이동, 끝단 스위치 검사는
   매 스텝 전에 펌웨어가 한다.
2. **레이저 출력** — duty 0~255. 2 초 keepalive 가 끊기면 스스로 끈다.
3. **PTZ 중계** — 호스트가 만든 Pelco-D 프레임을 RS-485 로 그대로 내보낸다.
4. **자율 안전** — 호스트가 멎어도 모터·레이저·PTZ 가 켜진 채 남지 않게 한다.

---

## 끝단 스위치 규칙

보드에는 축마다 양 끝 스위치가 있다. 규칙은 하드웨어 팀의 것을 그대로 받았다.

| 상황 | 펌웨어 동작 | 호스트 처리 |
|---|---|---|
| 출발하려는 쪽 끝이 이미 눌려 있음 | 출발 안 함, `ENDSTOP_HIT` 응답 | 정상 응답으로 처리 (조그 무시) |
| 출발 때 눌려 있던 스위치가 허용 스텝 안에 안 풀림 | 축 fault + 비상정지 | 대시보드에 fault 표시 |
| 반대쪽 스위치가 새로 눌림 | 축 fault + 비상정지 | 〃 |
| 최대 이동량 안에 스위치를 못 만남 | 축 fault + 비상정지 | 〃 |

비상 해제는 `EMERGENCY_RESET` 하나다. 대시보드 MCU 패널의 "비상 해제" 버튼이
`bd-api → bd-control → 보드` 로 이 명령을 보낸다. 시리얼 owner 는 여전히 bd-control
하나다.

최대 이동량과 이탈 허용 스텝은 **포트가 아니라 렌즈 링에 귀속**시켰다. 하드웨어 수정으로
줌·포커스 모터가 포트째 서로 바뀐 적이 있는데, 빌드 플래그 하나로 축 매핑만 바꾸고
링별 상수는 그대로 따라가게 했다.

---

## 레이저

- `SET_LASER [on, duty]`. duty 0 은 핀을 꺼짐 레벨에 고정하고 PWM 을 뗀다.
- 출력 회로가 반전이라 펌웨어가 `255 - duty` 로 뒤집는다. 호스트는 "클수록 밝다" 만 안다.
- 부팅 때는 핀모드를 정하기 **전에** 꺼짐 레벨을 먼저 쓴다. 전원 인가 순간 출력이 뜨는
  것을 막는 순서다.
- 2 초 안에 `SET_LASER on` 이 다시 오지 않으면 끈다. 호스트는 1 초마다 재전송한다.
  v1.0 의 keepalive 규칙 그대로다.
- 비상 중에는 ON 을 거부한다.

낮은 duty 는 낮에 육안으로 거의 안 보인다. "명령은 갔는데 안 켜진다" 는 문의가 오면
보드가 보고하는 `laser_duty` 가 설정값을 따라오는지부터 본다. 따라오면 출력 경로는
정상이고, 남은 것은 밝기다.

---

## PTZ 중계와 dead-man

`PTZ_RAW <bytes>` 는 받은 바이트를 RS-485 로 그대로 쓴다. 펌웨어는 Pelco-D 를 해석하지
않되, 7 바이트·체크섬이 맞는 프레임이면 **이동인지 정지인지만** 본다.

- 이동 프레임 뒤 20 초 안에 새 프레임이 없으면 정지 프레임을 스스로 보낸다.
- 비상 중에는 정지 프레임만 통과시킨다.
- 부팅 때 정지 프레임을 한 번 보낸다.

짐벌은 마지막 명령을 계속 수행하는 장치라, 호스트가 이동 명령만 남기고 죽으면 끝까지
돈다. v1.0 에서는 이 방어가 호스트(safe state 발행)에만 있었다.

---

## 워치독 두 층 (변경 없음)

| 대상 | 조건 | 동작 |
|---|---|---|
| 레이저 | `SET_LASER on` 2 초 미수신 | 레이저만 OFF |
| 전체 | 유효 명령 30 초 미수신 | 비상 (모터 정지 · 레이저 OFF · PTZ 정지) |

메인 루프가 전부다. 수신 처리, 축 틱, 워치독, PTZ dead-man 이 한 바퀴에 돈다.

```cpp
// firmware/esp32s3-ctrl/src/main.cpp (발췌)
constexpr uint32_t PTZ_MOVE_MAX_MS            = 20000;
constexpr uint32_t WATCHDOG_TIMEOUT_MS        = 30000;
constexpr uint32_t LASER_KEEPALIVE_TIMEOUT_MS = 2000;

static void all_stop_safe() {
  g_zoom.stop();
  g_focus.stop();
  laser_off();
  ptz_stop_all();
}

static void check_watchdog(uint32_t now_ms) {
  if (!g_emergency && (now_ms - g_last_heartbeat_ms) > WATCHDOG_TIMEOUT_MS) {
    g_emergency = true;
    all_stop_safe();
  }
  if (g_laser_on && (now_ms - g_last_laser_on_ms) > LASER_KEEPALIVE_TIMEOUT_MS) laser_off();
}

// 호스트 프레임을 그대로 송신. Pelco-D (7B, checksum 일치) 면 이동/정지 판정해 dead-man 무장.
static void ptz_relay(const uint8_t *data, uint8_t len) {
  Serial1.write(data, len);
  if (len == 7 && data[0] == 0xFF) {
    const uint8_t cs = (uint8_t)(data[1] + data[2] + data[3] + data[4] + data[5]);
    if (cs == data[6]) {
      // cmd2 비트: 0x02 R 0x04 L 0x08 U 0x10 D 0x20 tele 0x40 wide — 하나라도 있으면 이동
      const bool moving = (data[3] & 0x7E) != 0 || data[2] != 0;
      g_ptz_addr = data[1];
      g_ptz_moving = moving;
      if (moving) g_ptz_stop_at_ms = millis() + PTZ_MOVE_MAX_MS;
    }
  }
}

static void ptz_check_deadman(uint32_t now_ms) {
  if (g_ptz_moving && (int32_t)(now_ms - g_ptz_stop_at_ms) >= 0) ptz_stop_all();
}

void loop() {
  handle_incoming();
  const uint32_t now_us = micros();
  const uint32_t now_ms = millis();
  if (!g_emergency) {
    tick_axis(g_zoom, bd_proto::AXIS_ZOOM, now_us);
    tick_axis(g_focus, bd_proto::AXIS_FOCUS, now_us);
  }
  check_watchdog(now_ms);
  ptz_check_deadman(now_ms);
}
```

`ptz_relay` 가 Pelco-D 를 해석하는 것은 "이동인가 정지인가" 한 비트뿐이다. 나머지는
바이트 그대로 지나간다. Pelco-D 를 쓰는 한 짐벌이 바뀌어도 펌웨어는 그대로다.

---

## 보드 상태를 대시보드로

bd-control 이 1 초마다 `GET_STATUS` 를 보내 결과를 SQLite KV(`mcu.status`)에 쓴다.
bd-api 는 그 KV 를 읽어 주기만 한다. 시리얼을 여는 프로세스는 늘지 않는다.

STATUS 14 바이트: 비상 여부, 줌·포커스 위치, 끝단 스위치 4비트, 축별 fault 코드,
현재 레이저 duty, PTZ 이동 중 여부.

현장에서 "버튼을 눌러도 안 움직인다" 를 가르는 순서가 이 패널로 정해졌다.
통신 오류인지(`error`), 비상 잠금인지(`emergency`·fault 코드), 끝단에 닿은 것인지
(스위치 비트)가 한 화면에 나온다.

---

## USB 재연결 복구

보드가 빠졌다 붙으면 장치 노드 번호가 바뀐다. bd-control 은 기동 때 연 노드를 쥐고
있어서 이후 쓰기가 전부 I/O 오류가 되고, 대시보드에서는 "모든 제어 불능" 으로 보인다.
복구 경로를 둘 두었다.

1. udev 규칙이 보드의 add 이벤트에 bd-control 컨테이너를 재시작한다.
2. bd-control 이 전송 유실을 5 회 연속 만나면 스스로 종료하고, 컨테이너 재시작 정책이
   다시 올린다.

둘 중 하나만으로도 복구되지만 udev 가 안 도는 환경(다른 호스트)을 위해 둘 다 남겼다.

---

## 회고

### 펄스는 나가는데 모터가 안 돈다

처음에는 스텝 구동부를 직접 짰다. 보드는 ACK 를 돌려주고 위치 카운터도 올라가는데
렌즈가 안 움직였다. 같은 Jetson USB 포트에서 하드웨어 팀의 테스트 스케치를 올리면
모터가 돌았다.

판별용 빌드(`esp32s3-hwtest`)를 따로 만들었다. 하드웨어 팀 스케치의 구동부 원문에
hwlink 명령부만 붙인 것이다. 이 빌드로 대시보드 조그가 정상 동작하는 것을 확인한 뒤,
운영 펌웨어의 구동부를 스케치 방식(2상 풀스텝, 스텝 주기 하한 1500 µs)으로 바꿨다.
차이는 여자 방식과 타이밍이었고, 토크 여유가 없는 렌즈 링에서는 그 차이가 "돈다/안
돈다" 로 나타났다.

교훈: 통신 계층의 성공(ACK·카운터)은 기계가 움직였다는 증거가 아니다. 공급자 쪽
레퍼런스가 있으면 **같은 하드웨어에서 A/B** 부터 한다.

### 핀맵 문서의 오기 한 글자

포커스 축만 한 방향이 약하고, 방향을 뒤집으면 공회전이 450~750 스텝으로 들쭉날쭉했고,
홈 위치가 실행마다 50~120 스텝씩 흘렀다. 소프트웨어로 백래시 보정값을 키우고, 보정을
버리고 한 방향 접근으로 바꾸는 데 일주일을 썼다.

원인은 핀맵 문서에 코일 핀 하나가 다르게 적혀 있던 것이다. 배선되지 않은 핀을
구동하고 있었고, 포커스 모터는 코일 3개로 돌고 있었다. 정정 후 홈 반복 편차는
18 스텝으로 줄었다.

교훈: "가변적인 기계 유격" 처럼 보이는 것이 스텝 손실일 수 있다. 축 하나만 이상하면
그 축의 결선을 코일 단위로 먼저 확인한다.

### 끝단 스위치 좌우가 반대

스위치 좌우 매핑이 문서와 실물에서 반대였다. `+` 조그가 눌린 스위치 쪽으로 밀어서
"이탈 실패 → fault" 가 났다. 줌을 한쪽으로 조그하면서 어느 스위치 비트가 풀리는지를
STATUS 로 보고 매핑을 고쳤다.

### 시리얼을 열면 보드가 리셋된다

USB-UART 브리지의 DTR/RTS 가 보드의 리셋·부트 핀에 물려 있다. 호스트가 포트를 열며
이 선을 건드리면 보드가 재부팅한다. pyserial 에서 두 선을 assert 상태로 유지하도록
고정했다. 플래시할 때는 반대로 이 선이 필요하므로, 플래시 전에는 bd-control 을
반드시 내린다.

---

## 빌드 / 플래시

```bash
docker stop bd-control                       # 포트 점유 해제
pio run -d firmware/esp32s3-ctrl -e esp32s3 -t upload --upload-port <serial-port>
sudo systemctl restart birddetect
```

udev 가 보드 삽입에 bd-control 을 자동 기동하므로, 업로드 직전에 포트를 잡은
프로세스가 없는지 한 번 더 본다.

---

## 관련 문서

- [`../docs/control.md`](../docs/control.md) — 호스트 측 액추에이터 계층
- [`../docs/autofocus.md`](../docs/autofocus.md) — 이 보드 위에서 다시 짠 AF
- [`../docs/changes-v1.1.md`](../docs/changes-v1.1.md) — v1.0 이후 변경 전체
