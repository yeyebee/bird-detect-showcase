# esp32s3-ctrl — ESP32-S3 제어보드 펌웨어

Jetson 과 장치 사이에 놓인 제어보드의 펌웨어다. 스텝모터 2 축, 레이저 PWM, 팬·틸트용
RS-485 를 한 보드에서 구동하고, 호스트가 멈췄을 때 장치를 스스로 안전 상태로 돌린다.
호스트와는 hwlink 바이너리 프레임으로 통신한다.

- 원 저장소 대응: `firmware/esp32s3-ctrl/src/` — `main.cpp` (루프, dispatch, 워치독),
  `stepper.h` (축 구동), `proto.h` (프레임). 호스트 쪽은 `packages/hwlink/`.
- 보드는 협력 하드웨어 팀이 설계했다. 핀 배치와 회로는 그쪽 자료라 싣지 않는다.

---

## 1. 개요

| 항목 | 값 |
|---|---|
| MCU | ESP32-S3 (QFN56), 16 MB flash, 8 MB PSRAM |
| 호스트 링크 | 온보드 CH343 USB-UART, 115200 bps. hwlink 전용이며 디버그 출력을 내지 않는다 |
| 코어 | arduino-esp32 2.0.x (PlatformIO `espressif32` 6.x) |
| 펌웨어 | 버전 0.2.0, C++17 |
| 실행 모델 | 단일 super-loop. 수신·스텝·워치독을 폴링으로 처리한다 |
| 프로토콜 | hwlink — 헤더 8 바이트 + payload 0~255 바이트, CRC-8 두 개, 명령 9 종 |
| 출력 | 스텝모터 2 축 (28BYJ-48 + ULN2003), 레이저 PWM, 보조 출력 1 개, RS-485 (9600 bps 8N1) |
| 입력 | 끝단 스위치 4 개 (축마다 MIN, MAX) |
| 자율 타이머 | 레이저 keepalive 2 s · 팬·틸트 dead-man 20 s · 워치독 30 s |

## 2. 책임 범위

| 호스트 (`bd-control`) | 제어보드 |
|---|---|
| 무엇을 얼마나 — 스텝 수·방향·속도, 레이저 duty, Pelco-D 프레임 | 언제 — 스텝 타이밍, PWM 파형, RS-485 송신 |
| 표적 추적, 발사 정책, 오토포커스 | 매 스텝 전 끝단 검사, 축 fault 잠금 |
| keepalive · heartbeat 송신 | 타임아웃이 지나면 스스로 정지 |
| 보드 상태 폴링과 표시 | 상태 보고 (`STATUS`) |

리눅스 사용자 프로세스는 스텝 간격 수준의 타이밍을 보장하지 않는다. 타이밍이 필요한 일과
호스트가 없어도 꺼져야 하는 것을 보드에 둔다. 보드는 표적도 정책도 모른다.

## 3. 아키텍처

```mermaid
flowchart TD
  subgraph LOOP["loop — 한 바퀴"]
    RX["handle_incoming<br/>RX 버퍼 → 프레임 파싱 → dispatch"]
    AX["tick_axis × 2<br/>끝단 검사 → 스텝 1 회"]
    WD["check_watchdog<br/>워치독 30 s · 레이저 keepalive 2 s"]
    DM["ptz_check_deadman<br/>20 s"]
    RX --> AX --> WD --> DM
  end
  HOST["bd-control<br/>HwLink 클라이언트"] <-->|"CH343 USB-UART<br/>115200, hwlink 프레임"| RX
  AX --> MOT(["28BYJ-48 × 2<br/>ULN2003"])
  SW(["끝단 스위치 × 4"]) --> AX
  RX --> LAS(["레이저<br/>LEDC PWM 1 kHz 8-bit"])
  RX -->|"UART 9600"| PTZ(["RS-485<br/>PTS-308"])
```

모든 처리는 `loop()` 한 바퀴 안에서 끝난다. 블로킹 대기가 없으므로 프레임 수신, 두 축의
스텝, 타이머 검사가 서로를 막지 않는다. 비상 상태에서는 축 tick 만 건너뛴다.

## 4. hwlink 프레임 규약

### 4.1 프레임 구조

| offset | 필드 | 크기 | 내용 |
|---|---|---|---|
| 0 | sync | 1 | `0xA5` |
| 1 | cmd | 1 | 명령 또는 응답 코드 |
| 2~3 | seq | 2 | u16 little-endian. 응답은 요청의 seq 를 그대로 돌려준다 |
| 4 | len | 1 | payload 길이 0~255 |
| 5 | flags | 1 | 예약 (0) |
| 6 | crc8_hdr | 1 | 바이트 0~5 의 CRC-8 |
| 7 | crc8_pay | 1 | payload 의 CRC-8 (payload 가 없으면 0) |
| 8~ | payload | len | |

CRC 는 CRC-8/CCITT (poly `0x07`, init `0x00`, 반사 없음, xorout `0x00`) 다. 헤더와 payload 를
따로 검사하므로, 길이 필드가 깨진 프레임은 payload 를 기다리기 전에 버려진다.

### 4.2 명령 (호스트 → 보드)

| 코드 | 명령 | payload | 정상 응답 | 동작 |
|---|---|---|---|---|
| `0x01` | `PING` | — | `PONG` | heartbeat |
| `0x10` | `STEP_MOVE` | 6 B: axis u8, dir u8, steps u16, speed_hz u16 (LE) | `ACK` 또는 `ENDSTOP_HIT` | 축 이동 시작. 즉시 응답한다 |
| `0x11` | `STOP_ALL` | — | `ACK` | 두 축 정지 |
| `0x20` | `GET_STATUS` | — | `STATUS` | 상태 14 바이트 |
| `0x30` | `EMERGENCY_STOP` | — | `ACK` | 비상 상태 진입 |
| `0x31` | `EMERGENCY_RESET` | — | `ACK` | 비상과 축 fault 해제, 레이저 off |
| `0x40` | `SET_LASER` | 1~2 B: on/off, duty | `ACK` | 레이저 출력 |
| `0x41` | `SET_OUTPUT2` | 1 B: on/off | `ACK` | 보조 출력 |
| `0x50` | `PTZ_RAW` | 1~64 B | `ACK` | payload 를 RS-485 로 그대로 송신 |

`axis` 는 0 = 줌, 1 = 포커스다. `dir` 은 1 = `+` (MAX 끝단 방향), 0 = `−` (MIN 끝단 방향)이다.

### 4.3 응답과 이벤트 (보드 → 호스트)

| 코드 | 응답 | payload |
|---|---|---|
| `0x81` | `ACK` | — |
| `0x82` | `STATUS` | 14 B ([9 절](#9-status-구조)) |
| `0x83` | `ENDSTOP_HIT` | axis 1 B |
| `0x8F` | `PONG` | — |
| `0xE0` | `ERROR` | 오류 코드 1 B |

| 오류 코드 | 이름 | 조건 |
|---|---|---|
| `0x01` | `BAD_PAYLOAD` | payload 길이 오류, 축 최대 이동량을 넘는 스텝 수 |
| `0x02` | `EMERGENCY` | 비상 상태에서 축 이동, 레이저 on, 보조 출력 on, 팬·틸트 이동 요청 |
| `0x03` | `BAD_AXIS` | 없는 축 번호 |
| `0x05` | `AXIS_FAULT` | fault 로 잠긴 축에 이동 요청 |
| `0xFF` | `UNKNOWN_CMD` | 정의되지 않은 명령 코드 |

보드는 요청 없이도 프레임을 보낸다. 이 **비요청 이벤트는 seq = 0** 이다. 이동 중 진행 방향
끝단이 눌려 정지하면 `ENDSTOP_HIT` (payload = axis)를, 이동 중 축 fault 가 판정되면 `ERROR`
(payload = `[0x05, axis, fault 코드]`)를 보낸다.

### 4.4 수신, 재동기, 호스트 클라이언트

- RX 버퍼는 320 바이트다. 가장 긴 프레임(8 + 255)보다 크다.
- 버퍼 선두가 sync 가 아니면 다음 sync 까지 버린다. 헤더 CRC 나 payload CRC 가 틀리면
  1 바이트를 버리고 다시 찾는다. 프레임이 아직 다 오지 않았으면 다음 바퀴를 기다린다.
- CRC 를 통과한 프레임은 종류와 무관하게 워치독 타이머를 다시 건다.

| 호스트 `HwLink` 클라이언트 | 규칙 |
|---|---|
| 직렬화 | 락 하나가 "전송 → 응답 수신" 을 묶는다. 여러 스레드가 같은 링크를 쓴다 |
| seq | 1~65535 를 순환한다. 0 은 이벤트 전용이라 쓰지 않는다 |
| 응답 | 타임아웃 1 s. 기다리는 중에 온 seq = 0 프레임은 세기만 하고 건너뛴다 (요청당 최대 8 개) |
| 재동기 | sync 앞의 바이트는 버리고 개수를 센다. 보드 리셋 직후의 부트 로그가 섞여도 프레임을 찾는다 |
| heartbeat | 유휴 중에도 5 s 마다 `PING` |
| 포트 open | DTR/RTS 를 assert 로 유지한다. 두 제어선이 보드의 자동 리셋에 쓰이므로, 호스트 프로세스를 재시작해도 보드는 리셋되지 않는다 |
| 장치 유실 | 유실 오류가 5 회 연속이면 `bd-control` 이 종료하고 컨테이너 재시작 정책이 다시 띄운다. udev 규칙은 보드에 고정 장치 이름을 붙이고, 재연결되면 컨테이너를 재시작한다 |

```mermaid
sequenceDiagram
  participant H as bd-control
  participant B as 제어보드
  participant M as 포커스 모터
  H->>B: STEP_MOVE seq 41, 포커스, MIN 방향, 3000 스텝, 650 Hz
  B-->>H: ACK seq 41
  loop 약 3 ms 마다
    B->>B: 끝단 스위치 검사
    B->>M: 스텝 1 회
  end
  Note over B: MIN 끝단 눌림, 정지
  B-->>H: ENDSTOP_HIT seq 0
  H->>B: GET_STATUS seq 42
  B-->>H: STATUS seq 42, 14 바이트
```

## 5. 스텝모터 구동

### 5.1 시퀀스와 단위

28BYJ-48 의 8 단계 하프스텝 시퀀스를 쓴다 (코일 A B C D).

| 인덱스 | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|---|
| 여자 패턴 | 1000 | 1100 | 0100 | 0110 | 0010 | 0011 | 0001 | 1001 |

구동은 **2상 풀스텝**이다. 코일 두 개가 함께 켜지는 홀수 인덱스만 밟아 토크를 확보한다.
tick 한 번에 인덱스가 두 칸 가고, 위치 카운터는 2 씩 변한다. 호스트가 다루는 스텝 수,
위치, 이동 상한은 모두 **하프스텝 단위**다.

| 항목 | 값 |
|---|---|
| 속도 입력 | `speed_hz` (하프스텝/초). 0 이면 667 |
| 속도 범위 | 400~667 하프스텝/초 (단위 주기 1500~2500 µs 로 클램프) |
| tick 간격 | 단위 주기 × 2 = 3.0~5.0 ms. `micros()` 차의 부호 없는 비교라 카운터 wrap 에 안전하다 |
| 위치 | int32 누적 하프스텝, `+` 가 MAX 방향. 부팅 시 0 |
| 정지 | 코일을 모두 끈다 |

### 5.2 이동 규칙

- **유한 이동.** `STEP_MOVE` 의 스텝 수에 도달하면 정상 정지한다. 호스트가 명령을 더
  보내지 못해도 이동은 스스로 끝난다.
- **목표 연장.** 같은 방향으로 이동 중에 `STEP_MOVE` 가 다시 오면 목표만 늘린다. 버튼을
  누르고 있는 동안의 조그가 끊기지 않는다.
- **부팅 호밍 없음.** 리셋할 때 모터가 움직이지 않는다. 위치는 상대 좌표이고, 절대 기준이
  필요한 오토포커스는 실행마다 MIN 끝단으로 돌아간다.

| 축 | 끝에서 끝까지 | 최대 이동량 | 끝단 이탈 허용 |
|---|---|---|---|
| 줌 | 약 3,128 | 4,000 | 1,200 |
| 포커스 | 약 2,183 | 3,000 | 1,500 |

최대 이동량과 이탈 허용은 모터 포트가 아니라 **렌즈 링**에 붙인 상수다. 포트와 축의 대응은
빌드 플래그 `BD_MOTOR1_IS_FOCUS` 하나로 바꾸고, 링별 상수는 축을 따라간다.

### 5.3 끝단 스위치 규칙

| 상황 | 보드 동작 | 호스트가 받는 것 |
|---|---|---|
| 출발하려는 쪽 끝단이 이미 눌려 있음 | 출발하지 않는다 | 요청에 대한 `ENDSTOP_HIT` |
| 이동 중 진행 방향 끝단이 눌림 | 정지 | seq 0 `ENDSTOP_HIT` |
| 출발 때 눌려 있던 스위치가 이탈 허용 스텝 안에 풀리지 않음 | 축 잠금, 비상 진입 | fault 3 (`NO_RELEASE`) |
| 진행 반대쪽 스위치가 새로 눌림 | 축 잠금, 비상 진입 | fault 2 (`WRONG_DIR`) |
| 최대 이동량 안에 끝단을 만나지 못함 | 축 잠금, 비상 진입 | fault 4 (`MAX_TRAVEL`) |

두 스위치는 매 스텝 **전에** 읽는다. 잠긴 축은 `EMERGENCY_RESET` 으로만 풀리고, 대시보드의
"비상 해제" 버튼이 `bd-api → bd-control → 보드` 경로로 이 명령을 보낸다.

```cpp
// firmware/esp32s3-ctrl/src/stepper.h — AxisState::tick 의 스텝 전 검사 (발췌, 주석 정리)
const int di = dir > 0 ? 0 : 1;          // 진행 방향 쪽 스위치의 인덱스
for (int i = 0; i < 2; i++) {
  const uint8_t pin = sw(i);
  const bool act = pressed(pin);

  if (startPressed[i]) {                 // 출발 때 눌려 있던 스위치
    if (!act) {
      startPressed[i] = false;           // 벗어났다
    } else if (steps >= (long)release_steps) {
      lock(bd_proto::FAULT_NO_RELEASE);  // 허용 스텝 안에 벗어나지 못했다
      return TICK_FAULT;
    }
    continue;
  }
  if (!act) continue;

  if (i == di) {                         // 새로 눌린 진행 방향 끝단
    stop();
    return TICK_ENDSTOP_HIT;
  }
  lock(bd_proto::FAULT_WRONG_DIR);       // 반대쪽 스위치가 눌렸다
  return TICK_FAULT;
}

if (steps >= target) {                   // 호스트 요청량 도달 — 정상 정지
  stop();
  return TICK_NONE;
}
if (steps >= (long)max_travel) {
  lock(FAULT_MAX_TRAVEL);
  return TICK_FAULT;
}
// 이어서 시퀀스 인덱스 전진, 코일 출력, steps 와 position 갱신
```

## 6. 레이저 PWM

| 항목 | 값 |
|---|---|
| 생성 | LEDC 채널, 1 kHz, 8-bit |
| duty | 호스트 기준 0 = 꺼짐, 255 = 최대. 출력 극성은 펌웨어가 흡수한다 |
| duty 0 | PWM 을 떼고 출력을 꺼짐 레벨에 고정한다 |
| 부팅 | 핀 모드를 정하기 전에 꺼짐 레벨을 먼저 쓴다. 전원 인가 순간 출력이 뜨지 않는다 |
| `SET_LASER` payload | `[on]` 또는 `[on, duty]`. `[1]` 은 duty 255, `[1, d]` 는 duty d 로 켠다. `[0]` 과 `[1, 0]` 은 끈다 |

- **keepalive.** on 을 받을 때마다 시각을 기록한다. 2 초 동안 on 이 다시 오지 않으면 끈다.
  호스트는 켜져 있는 동안 1 초마다 on 을 다시 보낸다 ([`../docs/control.md`](../docs/control.md)).
- **비상 중에는 on 을 거부한다** (`ERROR EMERGENCY`). off 는 받는다.
- **`EMERGENCY_RESET` 은 레이저를 끄고 해제한다.** 해제가 곧 점등 재개가 되지 않는다.

## 7. PTZ 중계와 dead-man

`PTZ_RAW` 의 payload (1~64 바이트)를 RS-485 로 그대로 쓴다. 프레임을 만드는 것은 호스트다.
보드는 payload 가 7 바이트이고 sync 가 `0xFF` 이며 체크섬이 맞을 때, **이동인지 정지인지**만
판별한다.

| 규칙 | 내용 |
|---|---|
| 이동 판정 | Pelco-D `cmd1` 이 0 이 아니거나 `cmd2` 의 방향·줌 비트(`0x7E`)가 하나라도 있음 |
| dead-man | 이동 프레임 뒤 20 초 안에 다음 프레임이 없으면 같은 주소로 정지 프레임을 스스로 보낸다 |
| 비상 중 | 정지 프레임만 통과시킨다. 그 밖은 `ERROR EMERGENCY` |
| 부팅 | RS-485 를 연 뒤 정지 프레임을 한 번 보낸다 |

팬·틸트는 마지막 명령을 계속 수행한다. 이동 명령만 남기고 호스트가 사라지는 경우를 보드가
끝낸다. 20 초는 운영자가 수동 구동 버튼을 누르고 있을 수 있는 상한이다.

## 8. 워치독 계층

| 타이머 | 값 | 다시 거는 조건 | 만료 동작 | 호스트 쪽 주기 |
|---|---|---|---|---|
| 레이저 keepalive | 2 s | `SET_LASER on` | 레이저 off | keepalive 1 s |
| 팬·틸트 dead-man | 20 s | Pelco-D 이동 프레임 | 정지 프레임 송신 | 속도가 바뀔 때마다 프레임, 정지는 명시 송신 |
| 워치독 | 30 s | CRC 를 통과한 모든 프레임 | 비상 진입 | `PING` 5 s, `GET_STATUS` 1 s |

세 타이머는 독립이다. 레이저는 가장 짧은 창으로 따로 지키고, 워치독은 링크 전체가 끊긴
경우를 맡는다. 레이저 창과 워치독 창은 호스트 주기의 2 배 이상이다.

```mermaid
stateDiagram-v2
  [*] --> NORMAL: 부팅
  NORMAL --> EMERGENCY: 유효 프레임 30 s 없음
  NORMAL --> EMERGENCY: EMERGENCY_STOP
  NORMAL --> EMERGENCY: 축 fault
  EMERGENCY --> NORMAL: EMERGENCY_RESET
```

| 구분 | 내용 |
|---|---|
| 진입 — 워치독 만료, `EMERGENCY_STOP` | 두 축 정지, 레이저 off, 팬·틸트 정지 프레임 |
| 진입 — 축 fault | 해당 축 정지·잠금, 비상 플래그 |
| 비상 중 거부 (`ERROR EMERGENCY`) | `STEP_MOVE`, `SET_LASER on`, `SET_OUTPUT2 on`, 이동 `PTZ_RAW` |
| 비상 중 정상 처리 | `SET_LASER off`, 정지 `PTZ_RAW`, `STOP_ALL`, `PING`, `GET_STATUS` |

비상은 저절로 풀리지 않는다. 호스트는 기동할 때 `EMERGENCY_RESET` 을 한 번 보내 깨끗한
상태에서 시작한다.

## 9. STATUS 구조

`GET_STATUS` 의 응답 payload 는 14 바이트다.

| offset | 필드 | 형식 | 뜻 |
|---|---|---|---|
| 0 | `emergency` | u8 | 1 = 비상 상태 |
| 1~4 | `zoom_pos` | i32 LE | 줌 축 누적 하프스텝 |
| 5~8 | `focus_pos` | i32 LE | 포커스 축 누적 하프스텝 |
| 9 | `endstops` | 비트 | b0 줌 MIN · b1 줌 MAX · b2 포커스 MIN · b3 포커스 MAX (1 = 눌림) |
| 10 | `fault_zoom` | u8 | 줌 축 fault 코드 (0 = 정상) |
| 11 | `fault_focus` | u8 | 포커스 축 fault 코드 |
| 12 | `laser_duty` | u8 | 출력 중인 레이저 duty. 꺼져 있으면 0 |
| 13 | `ptz_moving` | u8 | 1 = 팬·틸트 이동 중 (dead-man 대기) |

`bd-control` 이 1 초마다 읽어 SQLite KV `mcu.status` 에 쓰고, 대시보드가 그 값을 보여 준다.
통신 오류, 비상 잠금, 끝단 도달이 한 화면에서 구분된다. 오토포커스는 `focus_pos` 로 실제
이동량을 센다 ([`../docs/autofocus.md`](../docs/autofocus.md)).

## 10. 빌드

| 항목 | 값 |
|---|---|
| 도구 | PlatformIO, `platform = espressif32@^6.9.0`, `framework = arduino`, 보드 정의 `esp32-s3-devkitc-1` |
| flash | 16 MB, 파티션 `default_16MB.csv`, 업로드 460800 bps |
| 플래그 | `-std=gnu++17` · `-DBD_FW_VERSION="0.2.0"` · `-DARDUINO_USB_MODE=1` · `-DARDUINO_USB_CDC_ON_BOOT=0` · `-DBD_MOTOR1_IS_FOCUS` |

```bash
docker stop bd-control                       # 포트 점유 해제
pio run -d firmware/esp32s3-ctrl -e esp32s3 -t upload --upload-port <serial-port>
sudo systemctl restart birddetect
```

## 11. 확인된 동작

| 항목 | 값 | 조건 |
|---|---|---|
| 명령 → 응답 왕복 | 평균 1.87 ms | 통합 시험 당일 제어 명령 282 건 |
| 포커스 축 홈 반복 편차 | 14~18 하프스텝 | MIN 끝단 기준, 실기 |
| hwlink 자동화 테스트 | 51 개 | 프레임 인코딩, CRC, 손상 프레임 거부, 응답 처리 |

---

## 관련 문서

- [`../docs/control.md`](../docs/control.md) — 호스트의 제어 루프와 액추에이터 계층
- [`../docs/autofocus.md`](../docs/autofocus.md) — 포커스 축 탐색 알고리즘
- [`../docs/hardware.md`](../docs/hardware.md) — 부품 구성
- [`README.md`](./README.md) — v1.0 의 Arduino Mega 2560 리그 펌웨어
