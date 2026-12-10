# Autofocus — 스텝모터 포커스 축의 contrast AF

포커스 링을 스텝모터로 돌리는 렌즈에서, 영상의 선명도를 피드백으로 초점을 찾는
알고리즘이다. 위치 엔코더 없이 끝단 스위치 하나를 기준으로 삼고, 모든 접근을 한
방향으로 통일해 기어열의 유격과 무관하게 같은 위치에 도달한다.

- 원 저장소 대응: `apps/control/src/bd_control/pipeline.py` (AF 워커),
  `apps/capture/src/bd_capture/pipeline.py` (선명도 발행),
  `apps/control/tests/test_af_backlash_sim.py` (유격 시뮬레이션).

---

## 1. 개요

| 항목 | 값 |
|---|---|
| 방식 | contrast AF. coarse → fine 2 단 스윕 뒤 한 방향 최종 접근 |
| 선명도 지표 | 프레임 중앙 1/3 영역의 Laplacian 분산 |
| 지표 발행 | 2 프레임마다. 캡처 5 fps 에서 2.5 Hz |
| 구동 축 | 28BYJ-48 + ULN2003, 위치 단위는 하프스텝 |
| 기준 위치 | MIN 끝단 스위치 |
| 탐색 간격 | coarse 100 → fine 25 → 최종 접근 25 / 10 하프스텝 |
| 구동 속도 | 650 하프스텝/초 |
| 소요 시간 | 38~39 s (실측) |
| 도착 품질 | 최종 선명도가 fine 최고점의 87~89% (실측, 도착 임계 85%) |
| 실행 | 대시보드 버튼 → `control.command.manual` (`kind = af`) → `bd-control` 워커 스레드 |

---

## 2. 구성 요소

### 2.1 선명도 지표

`bd-capture` 가 프레임을 공유 메모리에 쓴 직후 계산해 `capture.focus` 토픽으로 발행한다.

```
ROI   = 프레임의 가로 1/3 ~ 2/3, 세로 1/3 ~ 2/3      (1280×720 에서 427×240 px)
gray  = BGR → grayscale
score = Var( Laplacian(gray) )                       (3×3 커널, float64)
```

```python
# apps/capture/src/bd_capture/pipeline.py — _maybe_pub_focus_score (발췌)
h, w = frame.shape[:2]
roi = frame[h // 3 : 2 * h // 3, w // 3 : 2 * w // 3]
gray = cv2.cvtColor(roi, cv2.COLOR_BGR2GRAY) if is_color else roi
score = float(cv2.Laplacian(gray, cv2.CV_64F).var())
topic, payload = encode(FocusScoreEvent(seq=seq, ts_ns=ts_ns, score=score))
```

| 항목 | 값 |
|---|---|
| 메시지 | `FocusScoreEvent { seq, ts_ns, score }` |
| 발행 주기 | `focus_score_every = 2` 프레임. 5 fps 에서 0.4 s 간격 |
| 소켓 | `frame.ready` 와 같은 PUB 소켓(5559). 구독자가 토픽으로 거른다 |
| 계산 비용 | 중앙 ROI 만 계산한다. 1080p 의 ROI(640×360) 기준 약 1 ms |

점수의 절대값은 카메라·해상도·압축 방식에 따라 달라진다. AF 는 한 번의 실행 안에서 위치
사이의 **상대 비교**에만 쓰고, 고정 임계값과는 비교하지 않는다.

### 2.2 축 모델

| 항목 | 값 |
|---|---|
| 모터 · 드라이버 | 28BYJ-48 유니폴라 스텝모터 + ULN2003 |
| 위치 단위 | 하프스텝. `+` 가 MAX 끝단 방향 |
| 끝단 스위치 | MIN, MAX 각 1 개 |
| 끝에서 끝까지 | 약 2,183 하프스텝 |
| 펌웨어 이동 상한 | 3,000 하프스텝 |
| 속도 범위 | 400~667 하프스텝/초 (펌웨어가 클램프) |
| 위치 보고 | 보드 `STATUS` 의 `focus_pos` (int32, 누적 하프스텝) |

AF 가 기대는 펌웨어 규칙은 셋이다 ([`../firmware/esp32s3-ctrl.md`](../firmware/esp32s3-ctrl.md)).

- 매 스텝 전에 끝단 스위치를 검사하고, 진행 방향 스위치가 눌리면 그 자리에서 멈춘다.
- 진행 방향 스위치가 이미 눌려 있으면 출발하지 않는다.
- `STEP_MOVE` 는 수신 즉시 `ACK` 한다. 호스트는 `스텝 수 / 속도 + 0.05 s` 를 기다린 뒤
  `STATUS` 로 실제 위치를 읽는다.

보드의 위치 카운터는 부팅 시점을 0 으로 하는 상대값이다. AF 는 실행마다 MIN 끝단으로
돌아가 그 지점을 원점으로 삼는다. 이 문서의 위치는 모두 이 **홈 기준 좌표**다.

---

## 3. 설계 입력 — 초점 곡선

포커스 축 전 구간을 100 하프스텝 간격으로 훑어 잰 선명도다.

| 위치 (MIN 끝단 기준) | 선명도 |
|---|---|
| 0 ~ 500 | 33 ~ 35 |
| 600 | 324 |
| **700** | **5,154** |
| 800 | 31 |
| 900 이후 | 9 → 2 |

![포커스 위치에 따른 선명도](./img/af-focus-curve.png)

*포커스 축을 100 하프스텝 간격으로 잰 선명도. 초점이 맞는 폭은 100 하프스텝 미만이다.*

이 곡선과 기구 특성이 파라미터를 정한다.

| 입력 | 값 | 설계 반영 |
|---|---|---|
| 피크 폭 | 100 하프스텝 미만 (전 구간의 5% 이하) | coarse 간격 100, fine 간격 25 |
| 피크 대 바닥 | 5,154 대 33 | 조기 종료 임계 10%, 통과 판정 임계 50% |
| 축 전 구간 | 약 2,183 | coarse 누적 상한 2,600 |
| 홈 반복 편차 | 14~18 하프스텝 | fine 진입 여유 125 (coarse 간격 100 + 25), 최종 접근 여유 75 |
| 방향 반전 유격 | 수백 하프스텝, 일정하지 않음 | 방향 반전이 없는 한 방향 접근 |

---

## 4. 탐색 알고리즘

### 4.1 원칙

1. **한 방향 접근.** 어떤 위치든 "MIN 끝단 홈 → `+` 방향 이동" 으로만 도달한다. coarse,
   fine, 최종 접근이 같은 경로를 밟으므로, 홈 기준 스텝 수가 같으면 렌즈 위치가 같다.
   감속 기어열의 유격은 경로에서 상쇄되고, 정밀도는 끝단 스위치의 반복성에만 의존한다.
2. **관측으로 판정한다.** 스윕의 종료와 최종 정지는 목표 스텝 수가 아니라 선명도
   점수로 정한다.
3. **위치는 보드가 보고한 값으로 센다.** 호스트가 요청한 스텝 수를 더하지 않는다. 끝단에서
   멈춘 이동은 실제 이동량만큼만 반영된다.

### 4.2 순서

```mermaid
flowchart TD
  S(["AF 요청"]) --> H1["홈<br/>MIN 방향 3000, 끝단에서 정지"]
  H1 --> A1["+450 진입"]
  A1 --> C["coarse 스윕<br/>+100 간격, 피크 통과 시 조기 종료"]
  C --> H2["홈"]
  H2 --> A2["coarse 최고점 − 125 로 이동"]
  A2 --> F["fine 스윕<br/>+25 간격, 피크 통과까지"]
  F --> H3["홈"]
  H3 --> A3["fine 최고점 − 여유 로 이동<br/>여유 75, 재시도 때 150"]
  A3 --> L["최종 접근<br/>+25, 근접하면 +10"]
  L -->|"선명도 ≥ 0.85 × fine 최고점"| D(["정지 · done"])
  L -->|"시작점이 피크 뒤, 1 회만"| H3
  L -->|"통과 · 끝단 · 상한"| D
```

### 4.3 홈

MIN 방향으로 3,000 하프스텝을 요청한다. 축 길이보다 큰 값이므로 끝단 스위치가 이동을
끝낸다. 이미 MIN 스위치가 눌려 있어 출발이 거부되면(이동량 5 이하) `+850` 만큼 빠져나온
뒤 다시 홈으로 들어간다. 어디서 시작하든 기어가 같은 면에 닿은 상태로 출발하게 된다.

### 4.4 샘플

한 위치의 점수는 다음 순서로 얻는다.

1. 이동이 끝나면 0.25 s 정착을 기다린다.
2. 그 뒤 0.2 s 이후에 **수신한** 점수만 유효로 본다. 이동 중에 찍힌 프레임을 배제한다.
3. `seq` 가 서로 다른 점수 2 개를 모아 **최댓값**을 쓴다. 노출 변화와 움직이는 피사체로
   점수가 흔들리므로, 최댓값을 그 위치의 선명도 상한으로 삼는다.
4. 3 s 안에 유효한 점수가 하나도 없으면 AF 를 `failed` 로 끝낸다.

capture 의 타임스탬프는 다른 프로세스의 monotonic 시계라 비교하지 않는다. 신선도는 수신
시각과 `seq` 로 판정한다.

### 4.5 coarse 스윕

홈에서 `+450` 진입한 뒤 `+100` 간격으로 샘플한다. 진입량은 홈 직후의 유격 구간을 지나되
피크 앞에서 스윕이 시작되도록 잡은 값이다. 종료 조건은 셋 중 먼저 오는 것이다.

| 조건 | 판정 |
|---|---|
| 최고점을 본 뒤 점수가 최고점의 10% 아래로 3 회 연속 | 피크 통과 — 조기 종료 |
| 누적 2,600 하프스텝 | 전 구간 완료 |
| 이동량 5 이하 | MAX 끝단 도달 |

### 4.6 fine 스윕

다시 홈으로 돌아가 `coarse 최고점 − 125` 까지 이동한 뒤 `+25` 간격으로 샘플한다. 고정 폭의
창을 훑지 않고 **피크를 지날 때까지** 전진한다. 홈 위치가 조금 달라져도 피크가 스윕 범위
안에 들어온다.

- 통과 판정: coarse 최고점의 50% 이상을 한 번 본 뒤, 관측 최고점의 50% 아래로 2 회 연속.
- 상한: 24 샘플(진입점에서 +575). 끝단에 닿으면 그 자리에서 끝낸다.

### 4.7 최종 접근

세 번째로 홈에 돌아가 `fine 최고점 − 75` 에서 시작해, 점수가 fine 최고점의 85% 에 닿는 첫
샘플에서 멈춘다. 피크의 **앞쪽 어깨**에서 정지하므로 방향을 되돌릴 일이 없다.

```python
# apps/control/src/bd_control/pipeline.py — ControlPipeline._af_final (발췌, 로그 생략)
for attempt, margin in enumerate((AF_FINAL_MARGIN, 2 * AF_FINAL_MARGIN)):
    home_mcu = self._af_home("final" if attempt == 0 else "final-retry")
    pos = self._af_move(max(0, fine_best_pos - margin))
    best_s, below, outcome, seen_near = -1.0, 0, "max_steps", False
    for k in range(AF_FINAL_MAX_STEPS):
        score = self._af_sample()
        if score >= AF_ARRIVE_RATIO * fine_best:
            outcome = "arrived"
            break
        seen_near = seen_near or score >= AF_FINAL_NEAR_RATIO * fine_best
        if attempt == 0 and not seen_near and k + 1 >= AF_FINAL_FLAT_MAX:
            outcome = "passed_at_start"
            break
        if score > best_s:
            best_s, below = score, 0
        elif score < best_s * AF_PASSED_RATIO:
            below += 1
            if below >= AF_FINAL_PASSED_COUNT:
                outcome = "passed_at_start" if k <= AF_FINAL_PASSED_COUNT else "passed"
                break
        near = score >= AF_FINAL_NEAR_RATIO * fine_best
        moved = self._af_move(AF_FINAL_NEAR_STEP if near else AF_FINE_STEP)
        if abs(moved) <= AF_MOVE_EPS:
            outcome = "passed_at_start" if (attempt == 0 and not seen_near) else "endstop"
            break
        pos += moved
    if outcome != "passed_at_start":
        break
```

`_af_move` 의 반환값은 요청한 스텝 수가 아니라 이동 전후 `focus_pos` 의 차이다.

| 결과 | 조건 | 처리 |
|---|---|---|
| `arrived` | 점수 ≥ 0.85 × fine 최고점 | 정지 |
| `passed` | 관측 최고점의 50% 아래로 2 회 연속 | 정지 |
| `passed_at_start` | 시작 직후부터 하락. 또는 첫 시도에서 근접 점수(50%)를 보지 못한 채 8 샘플이 지나거나 끝단에 닿음 | 여유를 150 으로 늘려 1 회 재시도 |
| `endstop` | 이동량 5 이하 | 정지 |
| `max_steps` | 20 샘플 | 정지 |

점수가 fine 최고점의 50% 를 넘으면 보폭을 25 에서 10 으로 줄인다. 어느 결과든 워커는 마지막
위치의 선명도를 `final_score` 로 보고한다.

---

## 5. 파라미터

| 상수 | 값 | 뜻 |
|---|---|---|
| `AF_SPEED_HZ`, `AF_HOME_SPEED_HZ` | 650 | 샘플 구간 · 홈 이동 속도 (하프스텝/초) |
| `AF_HOME_STEPS` | 3000 | 홈 이동 요청량 |
| `AF_HOME_RELEASE` | 850 | 홈 출발이 거부됐을 때 빠져나오는 양 |
| `AF_HOME_ADVANCE` | 450 | 홈 직후 coarse 시작점까지의 진입량 |
| `AF_COARSE_STEP` | 100 | coarse 간격 |
| `AF_COARSE_MAX_STEPS` | 2600 | coarse 누적 상한 |
| `AF_EARLY_STOP_RATIO` / `_COUNT` | 0.1 / 3 | coarse 조기 종료 |
| `AF_FINE_STEP` | 25 | fine 간격 |
| `AF_FINE_LEAD` | 125 | coarse 최고점 앞 fine 진입 여유 |
| `AF_FINE_MAX_SAMPLES` | 24 | fine 샘플 상한 |
| `AF_PASSED_RATIO` / `AF_FINAL_PASSED_COUNT` | 0.5 / 2 | 피크 통과 판정 |
| `AF_FINAL_MARGIN` | 75 | 최종 접근 시작 여유 (재시도 때 2 배) |
| `AF_ARRIVE_RATIO` | 0.85 | 도착 임계 |
| `AF_FINAL_NEAR_RATIO` / `AF_FINAL_NEAR_STEP` | 0.5 / 10 | 근접 판정과 근접 보폭 |
| `AF_FINAL_FLAT_MAX` | 8 | 첫 시도에서 근접 점수 없이 허용하는 샘플 수 |
| `AF_FINAL_MAX_STEPS` | 20 | 최종 접근 샘플 상한 |
| `AF_SETTLE_SEC` | 0.25 | 이동 후 정착 대기 |
| `AF_FRAME_MARGIN_SEC` | 0.2 | 정착 뒤 추가로 버리는 수신 구간 |
| `AF_SAMPLES_PER_POS` | 2 | 위치당 점수 개수 (최댓값 채택) |
| `AF_SCORE_TIMEOUT_SEC` | 3.0 | 점수 미수신 시 실패 처리 |
| `AF_MOVE_EPS` | 5 | 이 이하의 이동량은 끝단에 막힌 것으로 본다 |

도착 임계를 올리면 피크에 더 가까이 멈추고 샘플 수가 늘어난다. 근접 보폭 10 은 도착
위치의 분해능을 10 하프스텝 이내로 만든다.

---

## 6. 소요 시간

한 번의 실행은 홈 3 회와 샘플 수십 개로 이루어진다.

| 구성 | 시간 | 근거 |
|---|---|---|
| 홈 1 회 | 4.67 s | 3000 / 650 + 0.05. 호스트는 요청량 기준으로 기다린다 |
| 홈 3 회 | 14.0 s | coarse, fine, 최종 접근 앞에 한 번씩 |
| 샘플 1 개 | 약 0.9~1.3 s | 정착 0.25 + 여유 0.2 + 점수 2 개 (0.4 s 간격) |
| 샘플 사이 이동 | 0.20 s / 0.09 s / 0.07 s | 100 / 25 / 10 하프스텝 |
| **전체 (실측)** | **38~39 s** | 정지 장면 |

홈 대기가 전체의 약 1/3 이다. 이 구간은 한 방향 접근의 비용이다. 대신 알고리즘에는 유격
보정값이 없다.

---

## 7. 실행 모델과 상태 보고

AF 는 `bd-control` 안의 워커 스레드(`af-sweep`)로 돈다. 메인 루프는 그동안에도 100 ms
주기로 돌며 레이저 keepalive 와 수동 명령을 처리한다. 워커와 메인 루프의 보드 명령은
hwlink 클라이언트의 락으로 직렬화된다. 동시에 실행되는 AF 는 하나다.

```mermaid
stateDiagram-v2
  [*] --> running: AF 요청
  running --> done: 최종 접근 종료
  running --> aborted: 조그 입력, MCU 리셋, 프로세스 종료
  running --> failed: 선명도 미수신, 보드 오류
```

상태는 SQLite KV `af.status` 에 JSON 으로 쓴다.

| `state` | 함께 쓰는 필드 |
|---|---|
| `running` | `started_ts_ns` |
| `done` | `best_pos`, `best_score` (fine 최고점), `final_pos`, `final_score`, `elapsed_sec` |
| `aborted` | `reason` (`jog` · `mcu_reset` · `shutdown`), `elapsed_sec` |
| `failed` | `error`, `elapsed_sec` |

- 중단은 실패와 구분한다. 운영자의 조그 입력은 AF 보다 우선하고, 그 경우 상태는 `aborted`
  와 사유로 남는다.
- 조그가 아닌 사유로 중단되거나 실패하면 워커가 `STOP_ALL` 을 보낸다.
- 선명도 구독이나 스텝모터가 구성되지 않았거나 AF 가 이미 실행 중이면 요청을 거부하고,
  명령 로그의 `error` 에 사유를 남긴다.
- 대시보드는 1 초마다 상태를 읽는다. 누가 시작했든 `running` 인 동안 AF 버튼과 조그 버튼을
  잠그고 경과 시간을 표시하며, 끝나면 완료·중단·실패를 다른 문구로 보여 준다.

---

## 8. 확인된 동작

| 항목 | 값 | 조건 |
|---|---|---|
| 소요 시간 | 38~39 s | 실기, 정지 장면 |
| 최종 선명도 / fine 최고점 | 87~89% | 실기. 도착 임계 85% |
| 홈 반복 편차 | 14~18 하프스텝 | 실기 |
| 유격 시뮬레이션 | 24 조합에서 피크 안착을 테스트로 고정 | 유격 6 종(450 · 650 · 900 고정, 혼합 3 종) × 피크 위치 4 곳 |
| 시뮬레이션 허용 오차 | 고정 유격 ±25, 가변 유격 ±50 하프스텝 | 렌즈의 실제 위치로 채점 |
| MIN 끝단이 눌린 채 시작 | 피크 ±25 안착을 테스트로 고정 | 출발 거부 → `+850` 이탈 → 재홈 경로 |

시뮬레이션은 모터 축 위치와 렌즈 위치를 따로 가진 기어 모델이다. 알고리즘은 모터 축
위치만 보고, 테스트는 렌즈 위치로 채점한다 ([`testing.md`](./testing.md)).

범위: 대비가 있는 정지 장면에서 잰 값이다. 줌 위치가 바뀌면 초점 피크의 위치도 달라지므로
줌을 바꾼 뒤에는 AF 를 다시 실행한다.

---

## 관련 문서

- [`control.md`](./control.md) — AF 워커가 속한 제어 프로세스, 수동 명령 중재
- [`../firmware/esp32s3-ctrl.md`](../firmware/esp32s3-ctrl.md) — 스텝모터 구동과 끝단 스위치 규칙
- [`hardware.md`](./hardware.md) — 렌즈 구동부 부품
- [`messages.md`](./messages.md) — `capture.focus` 이벤트
- [`testing.md`](./testing.md) — 유격 시뮬레이션 테스트
