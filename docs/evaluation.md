# Evaluation — 평가 방법과 도구

> 세 지표를 무엇으로 어떻게 세는가. 녹화본을 다시 추론하는 오프라인 도구, DB 타임스탬프만으로
> 내는 반응 시간 산출, 대시보드 버튼으로 진행하는 통합 시험의 자동화 구조를 적는다. 이 방법으로
> 잰 2026-11-26 의 숫자는 [`results.md`](./results.md) 에 있다.

---

## 개요

| 지표 | 정의 | 재는 도구 |
|---|---|---|
| 영상 탐지 정밀도 | 정탐 / (정탐 + 오탐) | 검토 시트, 라벨셋 평가, 통합 시험 |
| 음향 분류 정확도 | 정분류 / 분류 | 음향 평가, 통합 시험 |
| 방제 반응 시간 | 첫 탐지 → 장치가 명령에 응답한 시각. 기준 2 초 | 반응 시간 산출, 통합 시험 |

| 구성 요소 | 원 저장소 위치 | 입력 | 출력 |
|---|---|---|---|
| 박스 영상 | `tools/eval/annotate_segment.py` | 녹화 세그먼트 mp4 | 박스를 그린 mp4, 프레임별 CSV |
| 검토 시트 | `tools/eval/review_sheet.py` | 박스 영상의 CSV | 판정 입력용 xlsx (정밀도·재현율 수식) |
| 라벨셋 평가 | `tools/eval/eval_vision.py` | YOLO 형식 라벨셋 | TP/FP/FN, precision/recall/F1, 오류 이미지 |
| 음향 평가 | `tools/eval/eval_audio.py` | 라벨 폴더별 오디오 클립 | 정확도, 혼동행렬, 클립별 CSV |
| 반응 시간 산출 | `apps/api/src/bd_api/latency.py` | 운영 DB | 사건별 표, p50/p95/최대, CSV |
| 통합 시험 실행기 | `apps/api/src/bd_api/kolas.py` | `pool.json`, 운영 DB | 차시 기록 10 행, 표 2 개, CSV |
| 합성 클립 생성 | `tools/field/make_kolas_clip.py` | 조류 영상, 울음 음원 | 합성 mp4, `pool.json` 항목 |
| 자기 소리 차단 | `apps/api/src/bd_api/self_sound.py` | 천적음 재생 시각 | 차단 구간 판정 |

박스 영상, 라벨셋 평가, 음향 평가는 운영 컨테이너 안에서 운영 엔진과 운영 분류기를 그대로 불러
쓴다. 반응 시간과 통합 시험 집계는 운영 SQLite 의 `detections`, `control_commands`,
`sound_events` 를 읽어 계산한다.

---

## 1. 녹화본 기반 도구

### 1.1 박스 영상

연속 녹화 세그먼트를 운영 엔진으로 프레임마다 다시 추론해, 박스를 그린 mp4 와 프레임별 CSV 를
만든다. 평가의 첫 단계로 쓴다.

| 항목 | 값 |
|---|---|
| 추론 | 운영 TensorRT 엔진, NMS IoU 0.45. 대량 처리는 GPU PC 에서 같은 가중치의 `.pt` 로 돌린다 (`--weights`, `--imgsz 1280`) |
| 임계값 | `--draw-conf` 0.25 이상을 그린다. `--track-conf` 0.5 는 운영 트래커의 진입 기준이다 |
| 박스 색 | 빨강 = 유해조류, 노랑 = 유해조류 중 `others`, 초록 = `safe_bird`. 대시보드와 같은 색이다 |
| 선 굵기 | 굵은 선 = conf ≥ 0.5 (운영 트래커에 들어가는 탐지), 가는 선 = 0.25 ≤ conf < 0.5 |
| HUD | 세그먼트 시각(KST), 프레임 번호, 엔진명, 프레임의 탐지 수 |
| 인코딩 | ffmpeg libx264, preset veryfast, CRF 23, yuv420p. 녹화와 같은 설정 |
| CSV 열 | `frame, t_sec, kst, cls, name, conf, x1, y1, x2, y2, w, h` |

선 굵기로 "모델이 보지 못한 것" 과 "봤지만 운영 임계값 아래인 것" 이 한 화면에서 갈린다.
HUD 의 시각은 세그먼트 파일명의 UTC 타임스탬프에 `프레임 번호 / fps` 를 더해 KST 로 바꾼 값이라,
DB 의 탐지 타임라인과 맞춰 볼 수 있다.

### 1.2 검토 시트

박스 영상의 CSV 를 "사건" 행으로 묶어 스프레드시트로 낸다. 사람은 판정만 입력하고 집계는 수식
셀이 한다.

- **사건 분할**: conf ≥ 0.5 탐지를 프레임 순으로 훑으며, 같은 도메인(유해 / safe)의 직전 탐지와
  간격이 2 초 이내면 같은 사건으로 잇는다. 사건 행에는 구간, 프레임 수, 최대·평균 신뢰도, 종별
  건수, 최대 박스 크기가 들어간다.
- **시트 구성**: `events` (판정 드롭다운 정탐/오탐/보류), `misses` (박스 없이 지나간 새를 사람이
  기록), `summary` (수식), `legend`.
- **수식**: 정밀도 = 정탐 / (정탐 + 오탐), 재현율 = 정탐 / (정탐 + 미탐). 미탐은 `misses` 시트의
  행 수다. 유해 도메인과 safe 도메인, 종별 정탐·오탐 수를 따로 낸다.

### 1.3 라벨셋 평가

학습에 쓰지 않은 현장 이미지의 라벨셋(`images/`, `labels/`, YOLO 형식)으로 정밀도와 재현율을
낸다. 추론은 가장 낮은 conf 로 한 번만 하고, 지정한 conf 값들(`--conf 0.25,0.5`)로 걸러 각각
집계한다. 기본값은 conf 0.5, 매칭 IoU 0.5 다.

매칭은 greedy 다. 예측을 conf 내림차순으로 돌며, 아직 쓰이지 않은 정답 박스 중 키가 같고 IoU 가
가장 큰 것을 고른다. IoU 가 임계값 이상이면 TP 로 세고 그 정답을 소진한다. 남은 예측이 FP, 남은
정답이 FN 이다. 키를 클래스로 두면 class-level, 유해 / safe 로 두면 domain-level 수치가 된다.

출력은 class-level 과 domain-level 의 TP / FP / FN · precision · recall · F1, 종별 수치, 이미지별
CSV(`per_image_conf*.csv`), 틀린 이미지(`errors/`, 오탐 빨강 · 미탐 파랑 · 맞은 정답 초록)다.

### 1.4 음향 평가

운영과 같은 분류기(`YAMNetOnnxClassifier`)로 1 초 청크를 분류하고 클립 단위로 다수결한다.
ffmpeg 로 16 kHz mono 로 바꾼 뒤 16,000 샘플씩 자르고(1 초보다 짧은 클립은 0 으로 채운다),
청크마다 top-1 을 얻어 클립의 예측을 청크 다수결로 정한다.

정확도와 혼동행렬은 두 단위로 낸다. 라벨 단위는 종까지, 소리 분류 단위는 `harmful_call` /
`safe_call` / `mechanical` / `other` 넷이다. 클립별 결과는 `per_clip.csv` 에 청크 득표와 함께
남는다.

### 1.5 반응 시간 산출

추가 계측 없이 DB 의 타임스탬프만으로 계산한다. 대시보드 패널(`/api/reports/latency`), CSV
(`/api/reports/latency.csv?device=laser|sound`), 일괄 산출 스크립트(`tools/eval/actuation_latency.py`),
통합 시험 집계가 모두 `bd_api.latency` 의 같은 함수를 쓴다.

```
det→exec = t_exec − t_first
         = det→cmd (t_cmd − t_first, 트래커의 표적 확정 포함) + cmd→exec (t_exec − t_cmd)

t_first  탐지 에피소드의 첫 프레임     detections.ts_ns
t_cmd    방제 명령 발행                control_commands.command_ts_ns
t_exec   제어보드 ACK 수신             control_commands.execution_ts_ns
```

| 상수 | 값 | 의미 |
|---|---|---|
| `LIMIT_SEC` | 2.0 | 반응 시간 기준. det→exec 가 이 값 이하이면 "기준 이내" |
| `GAP_SEC` | 2.0 | 탐지 프레임 간격이 이보다 벌어지면 다른 에피소드 (5 fps 에서 10 프레임) |
| `DWELL_SEC` | 10.0 | 탐지가 이보다 오래 이어진 뒤의 발동은 전달 지연이 아니라 체류로 본다 |
| `SILENCE_SEC` | 5.0 | 천적음: 직전 재생 뒤 이만큼 조용했으면 새 발동 |

**레이저 사건의 산출 순서**

1. 구간 안에서 `track_id` 가 있는 방제 명령(`LASER*`, `PREDATOR*`)을 시간순으로 읽는다.
2. (세션, 트랙)마다 첫 명령만 남긴다. 추적 중 재발행은 평가하지 않는다.
3. 그 트랙의 탐지를 명령 시각 직전까지 읽어 **에피소드**를 자른다. 뒤에서 앞으로 걸으며 프레임
   간격이 `GAP_SEC` 를 넘는 곳에서 끊는다.
4. 에피소드 첫 프레임을 `t_first` 로 삼아 det→cmd, cmd→exec, det→exec 를 계산한다.
5. 통계 제외 사유를 붙인다. 행은 표에 남기고 통계에서만 뺀다.

```python
# apps/api/src/bd_api/latency.py — 탐지 에피소드 (발췌)
def _episode(conn, sid, tid, t_ref):
    """트랙의 t_ref 직전까지 이어진 연속 탐지 구간 → (프레임들, 끊김 수, 트랙 첫 출현 ts)."""
    frames = conn.execute(
        "SELECT ts_ns, stable_class, species, confidence FROM detections "
        "WHERE session_id=? AND track_id=? AND ts_ns BETWEEN ? AND ? ORDER BY ts_ns",
        (sid, tid, t_ref - LOOKBACK_NS, t_ref + 500_000_000),      # 최대 1 시간 전까지
    ).fetchall()
    if not frames:
        return None
    idx = len(frames) - 1
    ep_start = idx
    breaks = 0
    for i in range(idx, 0, -1):
        if frames[i]["ts_ns"] - frames[i - 1]["ts_ns"] > GAP_SEC * _NS:
            breaks += 1
            break
        ep_start = i - 1
    return frames[ep_start : idx + 1], breaks, frames[0]["ts_ns"]
```

| 통계 제외 사유 | 조건 | 근거 |
|---|---|---|
| 구간 이전 탐지 | `t_first` 가 조회 구간 시작보다 앞 | 측정 창 밖에서 시작된 신호다 |
| 체류 중 발동 | det→cmd > `DWELL_SEC` | 자동 모드 전환 전부터 떠 있던 트랙이거나 장치가 다른 표적에 쓰이던 경우다. 2~10 초대의 지연은 통계에 남는다 |

에피소드로 자르는 근거: 한 트랙이 오래 머물다 늦게 방제되면, 트랙 첫 출현을 기준으로 잰 값은
전달 지연이 아니라 체류 시간이 된다.

**천적음**은 `sound_events` 의 `predator_sound` 행으로 계산한다. 재생마다 트리거(`vision` /
`audio`)와 트랙이 기록되고, 영상 탐지로 나간 재생만 대상이다. 같은 새가 머무는 동안의 반복
재생은 빼고 **새 발동**만 통계에 넣는다. 새 발동은 직전 재생 뒤 `SILENCE_SEC` 넘게 조용했고,
트랙 에피소드가 그 직전 재생보다 뒤에 시작한 재생이다.

요약 통계는 건수, 중앙값, p95, 최대, 평균, 기준 이내 건수와 비율이다. 조회 구간은 KST 로 받고
기본값은 끝 시각의 12 시간 전부터, 최대 31 일이다. 요청할 때만 계산한다.

---

## 2. 통합 시험의 자동화 구조

세 지표를 한 번에, 작업 PC 없이, 누가 진행해도 같은 절차로 재기 위한 구조다. 사전 확인, 설정
변경, 복구, 집계를 전부 서버가 한다.

### 2.1 구성

| 요소 | 역할 |
|---|---|
| 대시보드 | `시험 시작`, `N차시 시작`, `시험 포기` 버튼과 차시 표 2 개 |
| `TrialRunner` (bd-api) | 한 차시를 스레드 하나로 진행한다. 한 번에 한 차시만 돈다 |
| `/api/kolas/*` | `session/start` · `next` · `abandon` (진행), `trials` · `trials.csv` (표), `agent/poll` · `agent/event` (재생 agent) |
| `runtime_state` KV (SQLite) | 모드·출력·게이트 설정, 회차(`kolas.session`), 차시 기록(`kolas.trial.NN`), 복구용 스냅샷(`kolas.active`) |
| bd-control | KV 를 0.1 초마다 읽어 모드와 출력을 반영하고, 1 초마다 제어보드 STATUS 를 읽어 `mcu.status` KV 에 쓴다 |
| bd-recorder | bd-control 이 발행한 명령 기록을 `control_commands` 에, 탐지와 음향 이벤트를 `detections` · `sound_events` 에 적재한다 |
| 재생 agent | 현장 노트북에서 1 초마다 서버에 작업을 묻는다(엣지 장치에서 노트북으로 들어가는 연결이 필요 없다). PIN 쿠키 대신 전용 토큰 헤더로 인증한다(상수 시간 비교). 작업을 받으면 파일 이름을 검사하고 전체 화면으로 재생해 `started` · `ended` 를 보고하며, 서버가 작업을 내리면 재생을 멈춘다. 최근 8 초 안에 poll 이 없으면 서버는 차시 시작을 거부한다 |
| `pool.json` | 시험 파일 목록. 클립마다 `domain`, `vision_species`, `audio_species`, `duration_s`, `call_plays`, `group` |

**합성 클립**은 조류 영상에 같은 종의 울음을 입혀 만든다. 영상 트랙은 `-c:v copy` 로 그대로 두고
음향만 AAC 로 붙인다. 기본 설정에서 울음은 영상 시작 1.5 초 뒤부터 2 초 이상의 간격으로
반복하되 한 클립에 최대 5 번이고, 영상 끝에서 잘리는 울음은 넣지 않는다. 넣은 횟수가
`call_plays` 로 기록되어 표의 "송출" 칸이 된다. 비유해 클립은 무음이다.

**재생 순서**는 회차를 열 때 한 번에 정한다. 클립의 `group` 이 작은 묶음이 먼저 오고, 섞는 것은
묶음 안에서만 한다. 풀이 10 개면 각 파일이 정확히 한 번 나온다. 풀이 10 개보다 작으면 모든
파일을 한 바퀴 다 쓴 뒤에 다시 섞어 잇는다.

### 2.2 한 차시의 진행

```mermaid
sequenceDiagram
    participant UI as 대시보드
    participant API as bd-api TrialRunner
    participant DB as SQLite
    participant CTL as bd-control · 제어보드
    participant AG as 재생 agent
    UI->>API: POST session/start
    API->>DB: 재생 순서 저장, 이전 차시 기록 삭제
    UI->>API: POST session/next
    Note over API: phase arming
    API->>DB: 시험 전 값 스냅샷, 수동 모드, laser.pwm 0, 추적 배율 0
    API->>DB: laser_manual_state on
    CTL->>DB: LASER_ON 명령 기록, mcu.status 에 duty 0
    API->>DB: 게이트 전환, 레이저와 PTZ 를 auto 로
    Note over API: phase waiting
    AG->>API: GET agent/poll
    API-->>AG: 작업 id, file
    AG->>API: event started
    Note over API: phase playing, 1 초마다 duty 감시
    AG->>API: event ended
    Note over API: phase finishing
    API->>DB: 설정 복구, 구간 집계, 차시 기록 저장
    UI->>API: GET trials
```

`TrialRunner` 와 bd-control 은 서로 직접 호출하지 않는다. 둘 다 SQLite 의 `runtime_state` KV 와
기록 테이블을 통해서만 만난다. 재생 구간의 탐지 → 명령 경로에는 운영과 같은 코드가 돈다.

진행 상태는 `idle → arming → waiting → playing → finishing → idle` 로 흐른다. 어느 phase 에서든
확인 실패, 시간 초과, duty 감지, 포기가 나면 복구를 거쳐 `idle` 로 돌아가고 차시는 `failed` 로
기록된다.

| phase | 하는 일 | 감시와 제한 |
|---|---|---|
| `arming` | 시험 전 값을 스냅샷으로 저장 → 레이저·PTZ 수동, `laser.pwm` 0, PTZ 추적 배율 0 → 수동 on 을 걸어 명령 ACK 와 보고 duty 0 을 확인 → 게이트 전환, 자동 모드 | 0.25 초 간격 최대 20 회 확인. 실패하면 자동 모드로 가지 않는다 |
| `waiting` | agent 가 작업을 가져가 재생 시작을 보고할 때까지 대기 | 0.5 초마다 duty 감시, 40 초 제한 |
| `playing` | 재생 구간. `started` 와 `ended` 보고가 도착한 시각이 집계 구간이다 | 1 초마다 duty 감시, 클립 길이 + 30 초 제한 |
| `finishing` | 1.5 초 대기(마지막 이벤트의 DB 적재) → 설정 복구 → 구간 집계 → 차시 기록 저장 → 다음 차시 번호 증가 | |

복구는 자동 모드 해제(레이저·PTZ 수동, 수동 off) → 0.4 초 대기 → 출력·배율·게이트 복구 → 모드
복구 순서다. bd-control 이 수동/off 를 읽어 간 뒤에 출력값이 돌아오게 하는 순서다. 모드는 재생
종료가 확인된 경우에만 시험 전 값으로 돌아간다. 작업이 agent 에 노출된 뒤 중단된 차시는, 재생을
시작했으면 `ended` 보고를 6 초까지 기다리고, 종료가 확인되지 않으면 수동으로 남긴다.

### 2.3 무장 검증

출력 0 확인은 "설정값을 0 으로 썼다" 가 아니라 "제어보드가 0 이라고 보고했다" 를 본다. 수동 on
을 한 번 걸어, 명령이 보드까지 갔는지(`LASER_ON` 기록)와 그때 보고된 duty 가 0 인지를 함께
확인한다.

```python
# apps/api/src/bd_api/kolas.py — TrialRunner._arm (발췌)
kv_set(conn, "laser.pwm", "0")
conn.commit()
self._sleep(1.0)            # bd-control 은 0.1 초마다 KV 를 읽는다 — 출력 0 이 먼저 반영되게
last_id = conn.execute("SELECT COALESCE(MAX(id), 0) FROM control_commands").fetchone()[0]
t_on = time.time_ns()
kv_set(conn, "laser_manual_state", "on")        # 수동 on 으로 명령 경로를 한 번 지난다
conn.commit()
acked = duty_ok = False
problem = ""
try:
    for _ in range(20):
        self._sleep(0.25)
        duty, at = mcu_laser(conn)              # 보드가 STATUS 로 보고한 duty 와 그 시각
        if at > t_on + self._mcu_fresh_ns:      # 수동 on 이후의 보고만 믿는다
            if duty != 0:
                problem = f"장치 레이저 duty 가 0 이 아님 ({duty})"
                break
            duty_ok = True
        if not acked:
            ...                                 # id > last_id 인 LASER_ON 행을 찾는다. error 가 있으면 중단
        if acked and duty_ok:
            break
finally:
    kv_set(conn, "laser_manual_state", "off")
    conn.commit()
if problem or not (acked and duty_ok):
    raise TrialError(409, problem or "…")       # 자동 모드로 넘어가지 않는다
```

### 2.4 발동 판정 규칙

시험 중에는 **영상 탐지는 레이저만, 울음 분류는 천적음만** 일으킨다. 영상 탐지 → 천적음
게이트(`audio.playback_enabled`)를 끄고 울음 분류 → 천적음 게이트(`audio.harmful_response_enabled`)
를 켠다. 두 경로를 끊어야 표마다 자기 지표만 잰다.

| 값 | 규칙 |
|---|---|
| 영상: 탐지 시각 | 레이저를 일으킨 트랙의 에피소드 첫 탐지. 레이저가 없으면 구간의 첫 탐지 |
| 영상: 장치 수신 시각 | 제어보드가 레이저 on 명령에 응답한 시각 |
| 영상: 반응 시간 | 구간 안 첫 레이저 사건의 det→exec (§1.5 의 함수, 통계 제외 사건은 뺀다) |
| 영상: 기준 이내 | 반응 시간 ≤ 2.0 초. 비유해 클립은 해당 없음 |
| 영상: 종 일치 | 유해 클립은 최다 탐지 종이 기대 종. 비유해 클립은 비유해조류로만 잡히고 유해 박스가 0 |
| 영상: 오발동 | 비유해 클립 구간에 `LASER_ON` 명령이 1 건 이상 |
| 음향: 유효 분류 | `harmful_call` 이고 신뢰도 > 0 이며 자기 소리 차단 구간 밖인 분류 |
| 음향: 탐지·재생 시각 | 울음 분류에 반응해 나간 첫 천적음 재생과, 그 직전 0.6 초 안의 마지막 유효 분류 |
| 음향: 종 일치 | 최다 분류 종이 기대 종. 동률이면 일치로 보지 않는다 |
| 음향: 오발동 | 비유해 클립 구간에 천적음 재생이 1 건 이상 |

### 2.5 표 두 개의 정의

차시마다 한 줄씩, 표가 둘이다. 종합 판정은 두지 않는다. CSV 도 표마다 파일 하나다.

| 표 | 열 |
|---|---|
| 비전 탐지 | 탐지 시각 · 장치 수신 시각 · 반응 시간(ms) · 종 · 2초 이내 · 종 일치 · 종별 탐지 횟수 · 정탐 · 오탐 · 정밀도 · 유해 프레임 · 비유해 프레임 · 레이저 명령 수 |
| 음향 종 분류 | 탐지 시각 · 재생 시각 · 반응 시간(ms) · 종 · 2초 이내 · 종 일치 · 울음 송출 횟수 · 분류 횟수 · 정분류 · 오분류 · 정확도 · 종별 분류 횟수 · 제외한 분류 수 · 천적음 재생 수 |

| 횟수 | 유해 클립 | 비유해 클립 |
|---|---|---|
| 영상 정탐 | 기대 종으로 잡힌 박스 수 | 비유해조류로 잡힌 박스 수 |
| 영상 오탐 | 유해 박스 − 정탐 + 비유해 박스 | 유해조류로 잡힌 박스 수 |
| 음향 정분류 | 기대 종으로 분류된 유효 분류 수 | 0 |
| 음향 오분류 | 유효 분류 수 − 정분류 | 유효 분류 수 |

- 영상의 탐지 1 건은 한 프레임의 박스 하나다. **종까지 맞아야 정탐**이다.
- 음향의 판정 1 건은 마이크의 유효 분류 1 건이다. 울음 한 번에 분류가 여러 건 나오므로 분모는
  송출 횟수가 아니라 분류 횟수다.
- 합계 줄은 완료된 차시의 정탐·오탐 합으로 낸 정밀도, 반응 시간의 평균·최대, `기준 이내 차시 수 /
  반응이 있어야 하는 차시 수` 를 적는다.
- 횟수는 기록을 읽을 때마다 `tally` 함수가 계산한다. 저장해 둔 숫자가 아니라서, 규칙을 고치면
  예전 기록에도 같은 규칙이 적용된다.

![통합 시험 — 비전 탐지 표](./img/trial-vision.png)

*이 규칙으로 채워진 2026-11-26 의 표. 결과는 [`results.md`](./results.md).*

---

## 3. 자기 소리 차단

천적음이 스피커로 나가는 동안의 마이크 분류는 **반응도 하지 않고 집계에도 넣지 않는다.** 자기가
낸 소리를 조류 울음으로 분류해 다시 반응하는 고리를 끊는다.

| 항목 | 값 |
|---|---|
| 차단 시간 | 가장 긴 천적음 음원의 길이 + 여유 0.15 초. 현재 음원 기준 2.38 + 0.15 = 2.53 초 |
| 음원 길이 | `ffprobe` 로 읽고 300 초 동안 캐시한다. 음원을 바꾸면 그 안에 따라간다 |
| 반응 쪽 | `AudioBridge` 가 마지막 재생 시작부터 차단 시간 안의 분류를 `self_sound` 사유로 건너뛰고 건수를 센다 |
| 집계 쪽 | 재생 시작 시각의 정렬 목록에서 `bisect_right` 로 직전 재생을 찾아, 그로부터 차단 시간 안의 분류를 뺀다. 뺀 건수는 "제외한 분류 수" 열로 남는다 |
| 범위 | 트리거가 영상이든 울음이든 모든 천적음 재생에 적용. 차단 중에도 영상 탐지에 의한 방제는 그대로 동작한다 |

반응과 집계가 같은 `guard_sec()` 값을 쓰므로, 반응에서 건너뛰는 구간과 집계에서 빼는 구간의
길이가 같다.

---

## 4. 확인된 동작

| 성질 | 구현 | 테스트 |
|---|---|---|
| 레이저 출력 0 이 장치에서 확인되기 전에는 자동 모드로 가지 않는다 | `_arm` 이 보드 보고 duty 와 `LASER_ON` 기록을 함께 확인 | `test_kolas.py` |
| 대기·재생 중 duty 가 0 이 아니면 즉시 중단한다 | `waiting` 0.5 초, `playing` 1 초 주기 감시 | |
| 어떤 경로로 끝나도 출력·배율·게이트를 시험 전 값으로 되돌린다 | `finally` 의 `_restore`. 서버가 재시작되면 기동 시 `kolas.active` 스냅샷으로 복구 | `test_kolas.py` |
| 재생 종료가 확인되지 않으면 자동 모드로 되돌리지 않는다 | 화면에 영상이 남아 있을 수 있으므로 수동으로 남긴다 | `test_kolas.py` |
| 실패한 차시는 넘어가지 않는다 | 완료 시에만 다음 차시 번호가 오른다. 같은 버튼이 같은 파일로 다시 한다 | `test_kolas.py` |
| 새 회차는 빈 표에서 시작하고 재생 순서에 중복이 없다 | 회차 생성과 이전 기록 삭제가 한 트랜잭션. 순서는 묶음 안에서만 섞는다 | `test_kolas.py` |
| 시각의 기준은 엣지 장치의 시계 하나다 | 집계 구간은 agent 보고의 도착 시각. 노트북 시계와 무관 | |
| 반응 시간은 트랙당 첫 명령과 에피소드 첫 탐지로 잰다 | `laser_rows`, `_episode`, `_exclusion` | `test_latency.py` |
| 자기 소리 구간의 분류에 반응하지 않고 집계에서도 뺀다 | `self_sound.guard_sec`, `is_self_sound` | `test_audio_bridge.py`, `test_kolas.py` |

`apps/api/tests/` 의 `test_latency.py` 13 함수와 `test_kolas.py` 7 함수가 위 규칙을 고정한다.
전체 절차는 2026-11-26 통합 시험에서 10 차시를 완료했고, 유해조류 8 차시 모두 레이저와 천적음이
2 초 안에 반응했다 ([`results.md`](./results.md)).

---

## 관련 문서

- [`results.md`](./results.md) — 이 방법으로 잰 2026-11-26 의 결과
- [`dashboard.md`](./dashboard.md) — 통합 시험 버튼과 반응 시간 패널
- [`recorder.md`](./recorder.md) — 평가의 원료인 연속 녹화
- [`models.md`](./models.md) — 비전·음향 모델 사양
- [`perception.md`](./perception.md) — 추적과 표적 선정
- [`audio.md`](./audio.md) — 음향 분류와 천적음 재생
- [`testing.md`](./testing.md) — 코드 테스트 전략
