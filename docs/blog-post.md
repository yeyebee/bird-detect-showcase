# 28픽셀짜리 까치를 0.4초 안에 — Jetson 조류 방제기 제작 기록

2026-12-11 · Bird Detect 제작 기록 · Jetson Orin Nano Super · YOLOv11n / TensorRT · YAMNet · ESP32-S3 · PTS-308 · FastAPI

논에 내려앉은 까치·까마귀·비둘기를 카메라와 마이크로 찾아서, 레이저와 천적 울음으로
쫓는 장치를 만들었다. 엣지 컴퓨터 한 대 위에서 탐지부터 발사까지 끝난다. 여섯 달 동안
335 번 커밋했고, 통합 시험에서 영상 탐지 정밀도 93.8%, 울음 분류 정확도 97.8%,
탐지에서 레이저 명령까지 평균 0.43 초를 기록했다.

이 글은 무엇으로 만들었고, 각 부분이 어떤 원리로 움직이며, 그 결과가 어떤 숫자로
확인됐는지를 적는다.

[![대시보드 시연 화면](./img/dashboard-demo.png)](./dashboard.md)

*운영자 대시보드의 시연 뷰. 빨간 박스가 유해조류다. 스트림 칸에는 현장 녹화 프레임을 넣어 찍었다. 화면 설명은 [dashboard.md](./dashboard.md).*

## 무엇으로 만들었나

| 구분 | 부품 | 모델 · 규격 |
|---|---|---|
| 컴퓨터 | 엣지 컴퓨터 | NVIDIA Jetson Orin Nano Super 8 GB, JetPack 6, 25 W 모드 |
| 눈 | 카메라 | USB UVC 카메라, 1280×720 을 초당 5 장 |
| 눈 | 렌즈 구동 | 28BYJ-48 스텝모터 2 개 + ULN2003 드라이버 (줌 링, 포커스 링) |
| 귀 | 마이크 | USB 오디오 어댑터(GeneralPlus)의 모노 입력, 16 kHz |
| 손 | 제어보드 | ESP32-S3 (16 MB flash, 8 MB PSRAM), CH343 USB-UART |
| 조준 | 팬·틸트 | PTS-308, RS-485 Pelco-D 9600 bps |
| 방제 | 레이저 | 520 nm 녹색 800 mW, 정전류 드라이버, PWM 1 kHz 8-bit |
| 방제 | 스피커 | 액티브 스피커, 종별 천적 울음 |
| 화면 | 운영 단말 | 태블릿의 웹 브라우저 |

| | 비전 | 음향 |
|---|---|---|
| 모델 | YOLOv11n, 7 클래스 | YAMNet 임베딩 + Dense head, 12 클래스 |
| 추론 | TensorRT FP32, 입력 1280, GPU | TFLite + ONNX Runtime, CPU |

소프트웨어는 일곱 개 컨테이너로 나뉜다. 캡처 → 추론 → 추적·판정 → 제어가 한 줄로
이어지고, 옆에서 음향 분류, 녹화, 대시보드 API 가 돈다. 프레임은 공유 메모리로, 이벤트는
ZeroMQ 로, 추론 요청은 gRPC 로 오간다. 프로세스는 서로의 코드를 부르지 않고 메시지
스키마로만 만난다.

부품별 사양은 [hardware.md](./hardware.md), 모델 사양은 [models.md](./models.md),
프로세스 구조는 [architecture.md](./architecture.md), 손으로 눌러 볼 수 있는 동작 모형은
[card.html](./card.html) 에 있다.

## 결과

2026-11-26, 조류 영상 10 개를 프로젝터와 앰프로 재생하고 카메라와 마이크가 그것을
실제 입력으로 받게 했다. 레이저는 출력을 0 으로 묶어 명령 경로를 쟀다.

| 지표 | 결과 |
|---|---|
| 영상 탐지 정밀도 | 93.8% (정탐 1,031 / 오탐 68) |
| 울음 종 분류 정확도 | 97.8% (45 / 46) |
| 탐지 → 레이저 명령 | 평균 426 ms, 최대 598 ms, 8 차시 모두 2 초 이내 |
| 울음 분류 → 천적음 재생 | 평균 14 ms |
| 비유해조류 차시의 오발동 | 0 건 |

![비전 탐지 차시별 표](./img/trial-vision.png)

*대시보드의 통합 시험 표. 3·7 차시는 비유해조류라 "발동 없음" 이 정답이다.*

세는 단위와 측정 조건은 [results.md](./results.md).

## 0.4초의 구성

반응 시간은 388, 397, 397, 402, 403, 404 ms 로 가지런하다. 설계한 값이 그대로 나온다.

```
캡처 5 fps          → 프레임 간격 200 ms
트래커 확정 조건    → 같은 트랙이 3 프레임 이어질 것
첫 탐지 + 2 프레임  = 400 ms 뒤에 레이저 명령
호스트 → 제어보드   ≈ 2 ms
```

| 구간 | 시간 | 정하는 것 |
|---|---|---|
| 추론 | p50 67 ms | TensorRT 엔진, 입력 1280 |
| 확정 대기 | 프레임 간격 × 2 = 400 ms | 트래커의 확정 프레임 수 |
| 명령 왕복 | 평균 1.87 ms | hwlink 프레임, USB-UART 115200 |

지연의 대부분은 "이 박스가 정말 새인가" 를 세 프레임 동안 확인하는 시간이다. 확정
프레임 수가 반응 시간과 오발동률을 함께 정하는 단일 파라미터다. 3 프레임에서 유해조류
차시 8 개가 모두 2 초 안에 반응했고, 비유해조류 차시의 오발동은 0 건이다.

통신 구간은 2 ms 로, 전체의 0.5% 다. 호스트와 보드 사이는 8 바이트 헤더의 바이너리
프레임이 명령-응답으로 오간다.

## 28×30 픽셀을 잡는 입력

카메라 프레임은 1280×720 이다. 이것을 640 입력에 맞추면 가로세로가 절반이 되고, 28×30 px
의 까치는 14×15 px 가 된다. 운영 엔진은 입력을 1280 으로 받아 프레임을 축소하지 않는다.

![같은 프레임의 640 입력과 1280 입력](./img/input-640-vs-1280.jpg)

*같은 녹화 프레임, 같은 가중치. 위는 전체 프레임, 아래는 흰 테두리 부분을 4 배 확대한 것.*

![입력 1280 엔진으로 다시 추론한 같은 녹화본](./img/detect-magpie.gif)

*같은 녹화본의 앞 6 초. 굵은 박스는 신뢰도 0.5 이상, 가는 박스는 그 아래다. 31 프레임
가운데 10 프레임을 0.5 이상으로 잡았다.*

| | 입력 640 | 입력 1280 |
|---|---|---|
| 28×30 px 의 까치 | 0 건 | 신뢰도 0.52~0.66 으로 탐지 |
| 추론 지연 p50 / p95 | 22 / 35 ms | 67 / 82 ms |

학습은 그대로 두고 추론 입력만 올렸다. 같은 가중치를 입력 1280 으로 ONNX 로 내보내고
Jetson 에서 TensorRT 엔진으로 빌드한다. 지연은 67 ms 로, 프레임 간격 200 ms 의 1/3 이다.

엔진은 FP32 다. 클래스가 5 개 이상인 모델에서 신뢰도 채널의 정밀도를 보존한다.

## 모델은 현장 녹화본으로 고른다

배포할 가중치는 검증 점수와 현장 녹화본의 재추론 결과를 함께 보고 정한다.

| 모델 | 구성 | 검증 mAP50 | 현장 녹화본의 배경 오탐 | 배포 |
|---|---|---|---|---|
| r4 | 현장 라벨셋 | 0.775 | — | 이전 운영 |
| r5 | 현장 라벨셋 + 웹셋 | 0.848 | 있음 | — |
| r6 | r5 구성 + 현장 배경 음성 샘플 | 0.818 | 0 건 | **운영 중** |

r6 는 현장 녹화에서 아무것도 없는 프레임을 배경 샘플로 넣어 학습했다. 세 모델을 같은
연속 녹화 세그먼트에 오프라인으로 돌려 박스 영상을 나란히 만들고, 배경 오탐이 없는
r6 를 올렸다. 이 비교가 가능한 것은 연속 녹화와 오프라인 재추론 도구가 있어서다
([evaluation.md](./evaluation.md)).

종 판정은 프레임 하나가 아니라 트랙의 누적으로 한다. 트랙마다 종별 표를 쌓고 다수결로
종을 정한다. 한 프레임의 흔들림이 방제 판단을 바꾸지 않는다
([perception.md](./perception.md)).

## 엔코더 없는 오토포커스

줌 링과 포커스 링은 28BYJ-48 스텝모터가 돌린다. 위치 엔코더는 없다. 끝단 스위치를
기준으로 하프스텝을 세어 위치를 안다.

![포커스 위치에 따른 선명도](./img/af-focus-curve.png)

*포커스 축을 100 하프스텝 간격으로 잰 선명도. 전 구간 약 2,183 스텝 가운데 초점이 맞는 폭은 100 스텝이 안 된다.*

선명도는 프레임 중앙 1/3 영역의 Laplacian 분산이다. 탐색은 세 단계다.

| 단계 | 보폭 | 하는 일 |
|---|---|---|
| 거친 스윕 | 100 스텝 | 전 구간을 훑어 피크가 있는 구간을 찾는다 |
| 정밀 스윕 | 25 스텝 | 그 구간을 다시 훑어 최고 선명도를 잰다 |
| 최종 접근 | 25 → 10 스텝 | 끝단에서 다시 출발해 선명도가 최고점의 85% 를 넘는 첫 지점에 선다 |

모든 이동은 MIN 끝단에서 출발해 한 방향으로만 접근한다. 기어의 유격이 얼마든 같은
방향으로 물린 상태에서만 재고 선다. 도착은 스텝 좌표가 아니라 관측한 선명도로 판정한다.

```python
# apps/control/src/bd_control/pipeline.py — 최종 접근 (발췌, 재시도 분기 생략)
for k in range(AF_FINAL_MAX_STEPS):
    score = self._af_sample()
    if score >= AF_ARRIVE_RATIO * fine_best:      # 관측으로 도착 판정 (0.85)
        outcome = "arrived"
        break
    if score > best_s:
        best_s, below = score, 0
    elif score < best_s * AF_PASSED_RATIO:        # 본 최고점의 절반 아래로 2 회 → 지나쳤다
        below += 1
        if below >= AF_FINAL_PASSED_COUNT:
            outcome = "passed"
            break
    near = score >= AF_FINAL_NEAR_RATIO * fine_best
    moved = self._af_move(AF_FINAL_NEAR_STEP if near else AF_FINE_STEP)   # 가까우면 10, 멀면 25
    if abs(moved) <= AF_MOVE_EPS:                 # 보드가 보고한 실제 이동이 0 → 끝단
        outcome = "endstop"
        break
    pos += moved
```

확인된 동작: 한 번에 38~39 초, 끝단 반복 편차 14~18 스텝, 도착 선명도는 최고점의 87~89%.
상세는 [autofocus.md](./autofocus.md).

## 끄는 판단은 제어보드가 한다

800 mW 레이저의 안전은 호스트의 상태에 기대지 않는다. 끄는 판단은 ESP32-S3 제어보드가
스스로 한다. 호스트는 레이저가 켜져 있는 동안 1 초마다 on 명령을 다시 보내고, 그 명령이
2 초 동안 오지 않으면 보드가 끈다.

```cpp
// firmware/esp32s3-ctrl — 워치독 (발췌)
constexpr uint32_t PTZ_MOVE_MAX_MS            = 20000;
constexpr uint32_t WATCHDOG_TIMEOUT_MS        = 30000;
constexpr uint32_t LASER_KEEPALIVE_TIMEOUT_MS = 2000;

static void check_watchdog(uint32_t now_ms) {
  if (!g_emergency && (now_ms - g_last_heartbeat_ms) > WATCHDOG_TIMEOUT_MS) {
    g_emergency = true;
    all_stop_safe();                 // 모터 정지 · 레이저 OFF · PTZ 정지
  }
  if (g_laser_on && (now_ms - g_last_laser_on_ms) > LASER_KEEPALIVE_TIMEOUT_MS) laser_off();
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

| 대상 | 조건 | 보드가 하는 일 |
|---|---|---|
| 레이저 | on 명령이 2 초 동안 다시 오지 않음 | 레이저를 끈다 |
| 팬·틸트 | 이동 프레임 뒤 20 초 동안 새 프레임 없음 | 정지 프레임을 스스로 보낸다 |
| 전체 | 유효한 명령이 30 초 동안 없음 | 비상: 모터 정지, 레이저 OFF, 팬·틸트 정지 |

PTS-308 은 마지막 명령을 계속 수행하는 장치다. 보드는 호스트가 보낸 Pelco-D 프레임을
RS-485 로 중계하면서 이동 프레임인지 정지 프레임인지 판별하고, 이동 뒤에 dead-man
타이머를 건다.

### 프레임 규약이 보드를 가린다

호스트와 보드 사이에는 8 바이트 헤더의 프레임 규약(hwlink) 하나만 있다. 제어 MCU 를
Arduino Mega 리그에서 ESP32-S3 보드로 바꿀 때 이 규약은 그대로였고, 명령 하나
(`PTZ_RAW`, 팬·틸트 프레임 중계)가 더해졌다. 호스트 쪽의 변경은 팬·틸트 프레임을 싸서
보내는 writer 하나다. 상세는 [firmware/esp32s3-ctrl.md](../firmware/esp32s3-ctrl.md).

## 울음을 종으로 듣고 그 종의 천적음을 낸다

마이크 입력은 1 초 단위로 YAMNet 임베딩을 거쳐 12 클래스로 분류된다. 유해조류의 울음이면
그 종의 천적 울음을 스피커로 낸다. 분류에서 재생 시작까지 평균 14 ms 다.

스피커와 마이크는 같은 공간에 있다. 장치가 낸 천적음이 마이크로 돌아오므로, 재생 직후의
분류는 입력에서 뺀다. 차단 구간은 "가장 긴 천적음의 길이 + 0.15 초" 이고, 지금 음원
기준 2.53 초다.

```python
# apps/api/src/bd_api/audio_bridge.py (발췌)
if (
    self._last_play_mono is not None
    and time.monotonic() - self._last_play_mono < self_sound.guard_sec()
):
    self._stats.skips_self_sound += 1        # 뺀 건수는 따로 센다
    self._record(source="audio", action="skip", reason="self_sound", ...)
    return
```

반응과 집계가 같은 차단 값을 쓴다. 뺀 건수는 숨기지 않고 따로 센다.

| 조건 | 분류 결과 |
|---|---|
| 천적음이 울리지 않는 구간 | 39 건 중 까치 38 건 (97%) |
| 통합 시험 전체 | 46 건 중 45 건 정분류 (97.8%) |

![음향 종 분류 차시별 표](./img/trial-audio.png)

*통합 시험의 음향 표.*

재생 조건은 그 밖에 종별 쿨다운(기본 30 초)과 종별 활성 토글이 있다
([audio.md](./audio.md)).

## 박스는 자기 프레임에만 붙는다

대시보드의 영상은 프레임과 박스를 한 채널로 보낸다. 서버가 프레임을 450 ms 붙들었다가,
그 사이 도착한 탐지 결과를 프레임 순번으로 맞춰 한 덩어리로 내보낸다. 네트워크 지연이
얼마든 박스는 자기가 나온 프레임 위에만 그려진다. 왕복 1 초가 넘는 원격 경로에서도
박스와 새가 어긋나지 않는다 ([dashboard.md](./dashboard.md)).

## 기록은 재추론할 수 있게 남긴다

탐지 이벤트, 제어 명령, 음향 분류는 SQLite(WAL)에 쌓인다. 영상은 두 가지로 남는다.

| 종류 | 내용 | 용량 |
|---|---|---|
| 이벤트 클립 | 유해조류 탐지의 앞뒤 구간 | — |
| 연속 녹화 | 5 분 세그먼트, 720p 5 fps, libx264 | 시간당 약 285 MB |

보존은 7 일 / 80 GB 롤링이다. 168 시간이 약 48 GB 라 상한 안에 들어온다. 연속 녹화본은
오프라인 재추론의 입력이 된다. 새 가중치와 새 엔진을 같은 장면으로 비교할 수 있다
([recorder.md](./recorder.md)).

## 시험은 버튼 열 개다

결과 표는 대시보드의 `1차시 시작` ~ `10차시 시작` 버튼으로 나온 것이다. 절차를 서버가
쥐고 있어 누가 눌러도 같은 시험이 된다.

차시 하나에서 서버가 하는 일:

1. 레이저 출력을 0 으로 내리고, **보드가 보고하는 duty 가 실제로 0 인지** 확인한다.
   확인되지 않으면 그 차시는 시작하지 않는다.
2. 영상 탐지는 레이저만, 울음 분류는 천적음만 일으키게 경로를 나눈다. 두 지표가 서로의
   입력을 건드리지 않는다.
3. 클립을 재생시키고, 끝나면 모든 설정을 시험 전 값으로 되돌린다.

판정 규칙도 코드에 있다. 종까지 맞아야 정탐이다.

```python
# apps/api/src/bd_api/kolas.py — 차시 한 건의 횟수 (발췌)
harmful_clip = clip.get("domain") != "safe_bird"
harm, safe = int(v.get("harmful_frames") or 0), int(v.get("safe_frames") or 0)
if harmful_clip:
    want_v = clip.get("vision_species")
    tp = int((v.get("species") or {}).get(want_v, 0)) if want_v else harm
    fp = harm - tp + safe          # 다른 종이나 비유해조류로 잡힌 박스는 오탐
else:
    tp, fp = safe, harm            # 비유해 클립에서 유해조류로 잡히면 오탐
```

- 횟수는 실제 건수 그대로 적는다. 사후 보정이 없다.
- 잴 수 있는 것만 칸으로 만든다.
- 뺀 것은 따로 센다 (천적음이 울리는 동안의 분류 건수).

절차 전체는 [evaluation.md](./evaluation.md).

## 확인된 수치

| 항목 | 값 |
|---|---|
| 영상 탐지 정밀도 | 93.8% (10 차시) |
| 울음 종 분류 정확도 | 97.8% |
| 레이저 반응 | 8/8 차시 2 초 이내, 평균 0.43 초 |
| 추론 지연 (입력 1280) | p50 67 ms, p95 82 ms |
| 호스트 → 제어보드 명령 왕복 | 평균 1.87 ms |
| 오토포커스 | 한 번에 38~39 초, 도착 선명도 최고점의 87~89% |
| 끝단 반복 편차 | 14~18 스텝 |
| 연속 녹화 용량 | 시간당 약 285 MB (720p, 5 fps) |
| 코드만 바뀐 컨테이너 재빌드 | 17 초 |
| 자동 테스트 | 535 건 |

측정 범위: 위 정밀도와 정확도는 프로젝터·앰프 재생 시험의 값이다. 야외 현장의 재현율은
이 표의 대상이 아니다.

## 더 읽을 것

- [hardware.md](./hardware.md) — 부품의 모델과 규격, 인터페이스.
- [models.md](./models.md) — 두 모델의 사양과 추론 경로.
- [architecture.md](./architecture.md) · [messages.md](./messages.md) — 프로세스 구조와
  프로세스 사이의 계약.
- [perception.md](./perception.md) · [control.md](./control.md) · [autofocus.md](./autofocus.md)
  — 추적, 조준, 초점의 알고리즘.
- [구성·동작 카드](./card.html) — 내려받아 브라우저로 열면 탐지 → 확정 → 레이저 →
  워치독을 버튼으로 돌려 볼 수 있다.
- [results.md](./results.md) — 시험 결과와 세는 단위.
- [testing.md](./testing.md) · [operations.md](./operations.md) — 테스트 전략, 배포와 운영.

코드는 이 저장소에 없다. 문서 안의 발췌가 전부다.
