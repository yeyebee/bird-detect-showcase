# bd-mega-stepper — v1.0 리그 펌웨어 (Arduino Mega 2560)

v1.0 의 제어 MCU 펌웨어 기록이다. 현행 운영 보드는 ESP32-S3 제어보드이고, 그 펌웨어는
[`esp32s3-ctrl.md`](./esp32s3-ctrl.md) 에 있다. 두 펌웨어는 같은 hwlink 프레임 규약을 쓴다.
호스트의 제어 코드는 보드 종류에 따라 갈라지지 않는다.

- 원 저장소 대응: `firmware/mega-stepper/` — `main.cpp`, `stepper.h`, `proto.h`,
  `as5600.h`, `tca9548.h`, `platformio.ini`.

---

## 1. 구성

| 항목 | 값 |
|---|---|
| 보드 | Arduino Mega 2560 (ATmega2560) |
| 빌드 | PlatformIO `atmelavr`, Arduino 프레임워크, C++17, 펌웨어 0.1.0 |
| 스텝모터 | 28BYJ-48 + ULN2003 ×2 (줌, 포커스). 초기 리그는 DRV8825 STEP/DIR 드라이버 |
| 구동 방식 | 8 단계 하프스텝. 기본 간격 1800 µs (약 555 하프스텝/초), 하한 500 µs |
| 끝단 스위치 | 4 개 (축마다 MIN, MAX) |
| 수동 조그 버튼 | 4 개, debounce 15 ms, 555 하프스텝/초 |
| 레이저 출력 | PWM 약 490 Hz, 8-bit. 드라이버 극성은 빌드 매크로로 맞춘다 |
| 호스트 링크 | USB 시리얼 115200 bps, hwlink 바이너리 프레임 |
| 팬·틸트 | 펌웨어 범위 밖. Jetson 이 USB-RS485 어댑터로 Pelco-D 를 직접 보낸다 |
| 옵션 | AS5600 12-bit 절대 엔코더 ×2 + TCA9548A I2C mux (400 kHz). 스텝 손실 진단용, 100 ms 폴링 |

역할 분담은 현행과 같다. 호스트는 "몇 스텝, 어느 방향, 어떤 속도" 와 레이저 duty 를
명령하고, 펌웨어는 스텝 타이밍과 끝단 검사, 통신이 끊겼을 때의 자율 정지를 맡는다.

---

## 2. 동작

| 기능 | 내용 |
|---|---|
| 스텝 타이밍 | `micros()` 의 부호 있는 차로 다음 스텝 시각을 판정한다. 카운터 wrap 에 안전하다 |
| 끝단 정지 | 매 tick 에 진행 방향 끝단을 읽어 눌리면 즉시 정지하고 seq 0 `ENDSTOP_HIT` 를 보낸다. 반대 방향 이동은 허용한다. 양쪽이 동시에 눌리면 정지한다 |
| 수동 조그 | 버튼을 누르는 동안만 이동한다. 원격 이동보다 우선하며, 그동안의 `STEP_MOVE` 는 `ERROR MANUAL_OVERRIDE` 로 거부한다 |
| 부팅 호밍 | 각 축을 MIN 방향으로 200 하프스텝/초로 보내 끝단에서 위치를 0 으로 둔다 |
| 레이저 | `SET_LASER [on, duty]`. 부팅 시 가장 먼저 출력을 꺼짐 레벨로 확정한다 |
| 레이저 keepalive | on 이 2 초 동안 다시 오지 않으면 끈다 |
| 워치독 | 유효 프레임이 30 초 동안 없으면 비상 상태: 두 축 정지, 레이저 off |
| 비상 상태 | `STEP_MOVE` 와 `SET_LASER on` 을 거부한다. `EMERGENCY_RESET` 으로 해제하며 이때 레이저를 끈다 |

---

## 3. 프레임 규약 호환성

프레임 구조(헤더 8 바이트 + payload, sync `0xA5`, CRC-8/CCITT 두 개, u16 seq)는 두 펌웨어가
같다. ESP32-S3 펌웨어의 규약은 Mega 규약의 상위 호환이다.

| 항목 | Mega 2560 (v1.0) | ESP32-S3 (현행) |
|---|---|---|
| 명령 | `PING` `STEP_MOVE` `STOP_ALL` `GET_STATUS` `EMERGENCY_STOP` `EMERGENCY_RESET` `SET_LASER` | 왼쪽 전부 + `SET_OUTPUT2` (0x41) · `PTZ_RAW` (0x50) |
| `STATUS` payload | 9 B — 비상 여부, 줌 위치, 포커스 위치 | 14 B — 앞 9 B 는 같고 끝단 비트, 축 fault, 레이저 duty, 팬·틸트 이동 여부 추가 |
| `STEP_MOVE` 응답 | 항상 `ACK` | `ACK`, 또는 출발 쪽 끝단이 눌려 있으면 `ENDSTOP_HIT` |
| 비요청 이벤트 (seq 0) | `ENDSTOP_HIT` | `ENDSTOP_HIT`, 축 fault `ERROR` |
| 보드 고유 오류 | `MANUAL_OVERRIDE` (0x04) | `AXIS_FAULT` (0x05) |
| 스텝 구동 | 하프스텝 | 2상 풀스텝, 위치 단위는 하프스텝 |
| 부팅 호밍 | 있음 | 없음 (상대 좌표) |
| 팬·틸트 | 호스트가 RS-485 직결 | 보드가 중계, dead-man 20 s |
| 레이저 PWM | 약 490 Hz | 1 kHz |
| 포트 open 시 DTR/RTS | 해제 | assert 유지 |

호스트는 이 차이를 세 군데에서 흡수한다.

- `STATUS` 파서는 9 바이트 이상이면 받고, 없는 확장 필드는 0 으로 채운다.
- `STEP_MOVE` 는 `ACK` 와 `ENDSTOP_HIT` 를 모두 정상 응답으로 처리한다.
- 지원하지 않는 명령에는 펌웨어가 `ERROR UNKNOWN_CMD` 를 돌려준다. Mega 펌웨어에
  `PTZ_RAW` 를 보내면 그렇게 된다.

---

## 4. ESP32-S3 제어보드로의 대체

스텝모터 2 축, 끝단 스위치 4 개, 레이저 출력, RS-485 를 한 장에 올린 제어보드가 이 리그를
대체했다. 보드는 협력 하드웨어 팀이 설계했다.

| 이어받은 것 | 새로 생긴 것 |
|---|---|
| hwlink 프레임 규약과 seq 0 이벤트 | 팬·틸트 중계와 dead-man |
| 레이저 keepalive 2 s | 축 fault 잠금 (이탈 실패, 반대쪽 감지, 최대 이동량 초과) |
| 워치독 30 s 와 비상 상태 모델 | 확장 `STATUS` 와 대시보드의 보드 상태 표시 |
| 매 스텝의 끝단 검사 | 시리얼 장치 하나로 모든 액추에이터 구동 |

프레임 규약을 유지했으므로, 호스트의 액추에이터 계층에 더해진 것은 Pelco-D 프레임을
`PTZ_RAW` 로 싸는 writer 하나다.

---

## 5. 빌드

| env | 용도 | 차이 |
|---|---|---|
| `mega` (기본) | 시연·검증 | `-DBD_TEST_MODE` — 호밍 상한 100 스텝 |
| `mega-prod` | 실장착 | 호밍 상한 5,000 스텝 |
| `mega-encoder` | 엔코더 장착 | `mega` + `-DBD_USE_ENCODER` |

```bash
pio run -d firmware/mega-stepper -e mega -t upload
```

---

## 관련 문서

- [`esp32s3-ctrl.md`](./esp32s3-ctrl.md) — 현행 제어보드 펌웨어와 hwlink 프레임 규약
- [`../docs/control.md`](../docs/control.md) — 호스트의 제어 계층
- [`../docs/hardware.md`](../docs/hardware.md) — 현행 부품 구성
