# Dashboard — 운영 대시보드

엣지 장치의 `bd-api` 가 내는 단일 페이지 운영 콘솔이다. 현장 태블릿, 장치에 직결한 키오스크
모니터, 터널을 거친 원격 브라우저가 같은 페이지를 연다. 영상과 탐지 결과를 보여 주고, 수동
조작과 정책 변경을 받아 제어 프로세스에 전달하고, DB 를 집계해 보고서를 낸다.

- 원 저장소 대응: `apps/api/src/bd_api/` (`app.py`, `frame_source.py`, `ws_bridge.py`,
  `sync_stream.py`, `auth.py`, `routes/`, `static/index.html`).

![시연 뷰 — 스트림과 조작 패널](./img/dashboard-demo.png)

*시연 뷰(1920×1080). 왼쪽은 스트림과 탐지 박스, 오른쪽 위는 요약 카드, 아래는 조작 패널이다. 이 캡처의 스트림 칸에는 현장 녹화 프레임을 넣어 찍었다.*

---

## 1. 개요

| 항목 | 값 |
|---|---|
| 서버 | FastAPI + uvicorn, 프로세스 하나(`bd-api`), 포트 8080 |
| 프런트엔드 | HTML 한 파일 3,562 줄. CSS 와 JavaScript 를 인라인으로 담는다. 빌드 단계 없음 |
| 라우트 | 95 개 (HTTP 93, WebSocket 2) |
| 영상 입력 | capture 의 `frame.ready` 이벤트(포트 5559)와 POSIX 공유 메모리 링 |
| 이벤트 입력 | ZeroMQ SUB — perception(5557), control(5558), heartbeat(5570) |
| 명령 출력 | ZeroMQ PUB `control.command.manual`(5561), SQLite `runtime_state` |
| 스트림 | 최신 프레임 JPEG, MJPEG, 동기화 MJPEG(프레임 + 탐지), WebSocket 이벤트 |
| 인증 | 공유 PIN + HMAC 서명 쿠키 |

## 2. 구성 요소

| 구성 요소 | 스레드 | 역할 |
|---|---|---|
| `FrameSource` | ZMQ SUB 스레드 | `frame.ready` 를 받아 공유 메모리에서 프레임을 읽고 JPEG 로 한 번 인코딩한다(품질 85). 모든 클라이언트가 그 버퍼를 공유한다 |
| `WSBridge` | ZMQ SUB 스레드 + asyncio task | 이벤트를 디코드해 `{"topic", "event"}` JSON 으로 모든 WebSocket 에 broadcast. 디코드한 이벤트를 내부 listener 에도 넘긴다 |
| `SyncStream` | worker 스레드 (20 ms tick) | 프레임과 탐지를 프레임 순번으로 묶어 확정 프레임을 만든다 |
| `HeartbeatMonitor` | ZMQ SUB 스레드 | 서비스별 마지막 heartbeat 를 기록하고 stale 을 판정한다 |
| `AudioBridge` | ZMQ SUB 스레드 | 탐지·음향 이벤트에 종별 천적음을 재생하고 재생 이벤트를 발행(5562)한다 |
| manual PUB 소켓 | 요청 스레드 (send lock) | 수동 조작 명령을 `bd-control` 로 발행한다 |
| REST 라우트 | uvicorn | 요청마다 SQLite 연결을 하나 연다. WAL 이라 읽기가 쓰기를 막지 않는다 |

ZMQ 수신은 asyncio 가 아니라 daemon 스레드에서 동기 API 로 poll 한다(100 ms). 받은 메시지는
`loop.call_soon_threadsafe` 로 이벤트 루프의 큐에 넘긴다.

## 3. 아키텍처

```mermaid
flowchart LR
    CAP["bd-capture"]
    PER["bd-perception"]
    CTL["bd-control"]
    DB[("SQLite WAL")]
    subgraph API["bd-api"]
        FS["FrameSource"]
        WB["WSBridge"]
        SS["SyncStream"]
        RT["REST 라우트"]
    end
    BR["브라우저<br/>index.html"]
    CAP -->|"frame.ready 5559, 공유 메모리"| FS
    PER -->|"perception.detection 5557"| WB
    CTL -->|"control.command 5558"| WB
    FS -->|"프레임"| SS
    WB -->|"탐지"| SS
    FS -->|"/stream/preview.jpg"| BR
    SS -->|"/stream/sync.mjpeg"| BR
    WB -->|"/ws/events"| BR
    BR -->|"REST"| RT
    RT -->|"control.command.manual 5561"| CTL
    RT <-->|"runtime_state, 집계"| DB
    CTL <-->|"runtime_state, 보드 상태"| DB
```

`bd-api` 는 시리얼 포트를 열지 않는다. 장치로 가는 경로는 `bd-control` 하나이고, 대시보드는
명령을 발행하거나 DB 의 키-값을 바꿀 뿐이다. 탐지에서 레이저·PTZ 까지의 방제 경로
(capture → inference → perception → control)는 `bd-api` 를 거치지 않는다. 천적음 재생은
`bd-api` 안의 `AudioBridge` 가 맡는다.

## 4. 화면 구성

### 뷰

헤더의 `시연 · 뷰어 · 제어 · 전체` 가 `body` 의 `data-view` 속성을 바꾸고, CSS 속성 선택자가
패널을 감추거나 재배치한다. 페이지를 나누지 않으므로 어느 뷰에서든 WebSocket 연결과 화면
상태는 하나다.

| 뷰 | 구성 | 쓰는 사람 |
|---|---|---|
| 시연 (`display`) | 스트림 옆에 요약 카드, 그 아래 PTZ·렌즈·레이저·스피커·마이크·Wi-Fi 를 2~3 열 그리드로 둔다. 설정·보고 패널은 그 아래 전폭 | 현장 진행자 (태블릿 한 화면) |
| 뷰어 (`viewer`) | PTZ, 마이크, 스피커, 종별 활성, 튜닝, Wi-Fi 패널을 감춘다 | 조작 없이 지켜보는 사람 |
| 제어 (`control`) | 반응 시간, 보고서, 클립 패널을 감추고 스트림을 작게 둔다 | 장치를 맞추는 사람 |
| 전체 (`full`) | 모든 패널 | 개발·점검 |

페이지가 쥐는 상태는 뷰, 테마, 동기화 토글 셋이고 `localStorage` 에 남는다. 저장값이 없으면
폭 1024 px 이하에서 제어 뷰, 그보다 넓으면 전체 뷰로 시작하고, 테마는 `prefers-color-scheme` 을
따른다.

![시연 뷰 — 어두운 테마](./img/dashboard-demo-dark.png)

*같은 화면의 어두운 테마.*

### 조작 패널

| 패널 | 하는 일 | 보장하는 성질 |
|---|---|---|
| PTZ 제어 | 8 방향 + 정지, 속도 슬라이더(0~63), 자동 추적 토글 | 누르는 동안만 움직이고 떼면 정지 명령을 보낸다. 호스트가 멈춰도 보드가 20 초 뒤 정지 프레임을 보낸다 |
| 렌즈 제어 | 줌·포커스 조그, AF 실행 | 조그는 유한한 스텝 묶음의 반복 전송이라 통신이 끊기면 스스로 멈춘다. AF 중에는 조그와 AF 버튼을 잠근다 |
| 레이저 수동 제어 | 자동 / 수동 ON / 수동 OFF | 수동 ON 도 보드의 2 초 keepalive 규칙 아래에 있다 |
| 스피커 재생 | 천적음 목록, 볼륨, 재생·정지 | 자동 재생과 같은 플레이어를 쓴다. 동시 재생은 1 개다 |
| 종별 활성 | 종마다 방제 on/off | 끈 종도 탐지와 기록은 그대로다. 방제만 나가지 않는다 |
| 오디오 정책 | 수음, 영상 탐지 → 천적음, 울음 분류 → 천적음, 종별 쿨다운 | 세 스위치가 독립이다 |
| 인식 튜닝 | 신뢰도 하한, 위협 점수 하한, 추적 배율, 레이저 세기 등 13 개 | 재시작 없이 반영된다. 서버가 범위를 검증한다 |
| 마이크 테스트 | 입력 레벨(dBFS), Mel·MFCC 스펙트럼, 녹음 | 약 20 Hz 로 갱신한다 |
| Wi-Fi 관리 | 주변 스캔, 프로필 등록, 전환 | 전환에 실패하면 AP 모드로 돌아온다 ([`network.md`](./network.md)) |

## 5. 스트림 구조

| 경로 | 형식 | 갱신 | 용도 |
|---|---|---|---|
| `/stream/preview.jpg` | JPEG 한 장, `no-store` | 페이지가 200 ms 마다 폴링 (5 fps) | 실시간 표시 |
| `/stream/preview.mjpeg` | `multipart/x-mixed-replace` | 순번이 바뀔 때마다, 50 ms 폴링 | `<img>` 만 쓰는 클라이언트 |
| `/stream/sync.mjpeg` | multipart, 파트 헤더에 탐지 목록 | 확정 프레임이 바뀔 때마다 | 원격 표시 |
| `/stream/sync.jpg` | 확정 프레임 한 장 (`burn=1` 이면 박스를 픽셀에 그린다) | 요청 시 | 외부 소비자 |
| `/ws/events` | JSON `{"topic", "event"}` | push | 박스 오버레이, 라이브 이벤트 |
| `/ws/mic` | JSON (RMS, peak, mel, mfcc) | 50 ms | 마이크 레벨 |

**실시간 경로.** 페이지는 최신 프레임 한 장을 폴링한다. `<img>` 에 MJPEG 를 직접 걸면
브라우저의 디코더 큐에 프레임이 쌓여 지연이 누적되지만, 폴링은 매 요청이 최신 한 장이라
쌓일 것이 없다. 박스는 WebSocket 의 `perception.detection` 을 받아 `<canvas>` 에 그리고,
트랙별로 마지막 갱신 뒤 700 ms 동안 유지한다. WebSocket 이 끊기면 2 초 뒤 다시 연결한다.

**박스 색.** 대시보드, 서버가 그리는 박스, 평가 도구가 같은 규칙을 쓴다. 라벨은
`종 #트랙번호 신뢰도` 다 (예: `까치 #1 89%`).

| 색 | 의미 |
|---|---|
| 빨강 | 유해조류 (종 확정) |
| 노랑 | 유해조류인데 종이 "기타" |
| 초록 | 비유해조류 |

### 프레임 순번 결합 — 동기화 스트림

영상과 박스가 서로 다른 연결로 오면 두 경로의 지연 차이만큼 박스가 다른 프레임 위에
그려진다. `/stream/sync.mjpeg` 는 서버에서 **프레임과 그 프레임의 탐지를 capture 가 매긴 순번
`seq` 로 결합해 한 파트로** 내보낸다. 불변식은 "박스는 자기 프레임에만 붙는다"이고, 대가는
고정 지연이다.

1. `on_frame(seq, ts, frame)` — 프레임을 출력 폭으로 줄여 `pending[seq]` 에 넣고 도착 시각을
   적는다. 먼저 와 있던 탐지(`early_dets[seq]`)가 있으면 붙인다.
2. `on_event(DetectionEvent)` — 세 경우로 나눈다. 프레임이 `pending` 에 있으면 좌표를 출력
   배율로 바꿔 붙인다. 아직 내보내지 않은 순번이면 `early_dets` 에 보관한다. 이미 내보낸
   순번이면 `dets_unmatched` 를 올린다.
3. worker 가 20 ms 마다 `pending` 을 순번 오름차순으로 보고, 도착 후 `hold` 가 지난 프레임을
   JPEG 로 인코딩해 확정한다. 순번 오름차순이 곧 도착 순서라, `hold` 가 남은 첫 프레임에서
   멈춘다.
4. 라우트가 확정 프레임의 순번이 바뀔 때마다 파트 하나를 쓴다.

```python
# apps/api/src/bd_api/sync_stream.py (발췌)
def on_event(self, ev: object) -> None:
    if not isinstance(ev, DetectionEvent):
        return
    d = {"tid": ev.track_id, "cls": ev.stable_class or ev.class_name, "sp": ev.species,
         "conf": round(float(ev.confidence), 3),
         "x1": float(ev.bbox.x1), "y1": float(ev.bbox.y1),
         "x2": float(ev.bbox.x2), "y2": float(ev.bbox.y2)}
    with self._lock:
        p = self._pending.get(ev.seq)
        if p is not None:                      # 그 프레임이 hold 중이다
            p.dets.extend(self._scale_dets([d], p.scale))
            self._stats["dets_matched"] += 1
        elif ev.seq > self._last_out_seq:      # 탐지가 프레임보다 먼저 왔다
            self._early_dets.setdefault(ev.seq, []).append(d)
        else:                                  # 이미 내보낸 프레임의 탐지
            self._stats["dets_unmatched"] += 1
```

```
--frame
Content-Type: image/jpeg
Content-Length: <바이트 수>
X-Seq: <프레임 순번>
X-Ts-Ns: <캡처 시각>
X-W: 800
X-H: 450
X-Hold-Ms: 450
X-Dets: [{"tid":1,"cls":"harmful_bird","sp":"magpie","conf":0.89,"x1":..,"y1":..,"x2":..,"y2":..}]

<JPEG 본문>
```

| 서버 파라미터 | 값 | 근거 |
|---|---|---|
| `hold_ms` | 450 | 추론 종단 지연이 약 130 ms 다. 탐지가 프레임을 놓치지 않는 여유 |
| 출력 폭 / JPEG 품질 | 800 px / 60 | 프레임당 약 35 KB (960 px·품질 70 은 약 64 KB) |
| `max_pending` | 20 프레임 | 넘치면 오래된 것부터 버리고 `frames_dropped` 로 센다 |
| 통계 | `frames_in/out`, `dets_matched/unmatched`, `frames_dropped` | `dets_unmatched` 증가는 `hold` 가 짧다는 신호다 |

**클라이언트 재생 버퍼.** 페이지는 `fetch` 의 `ReadableStream` 으로 multipart 를 직접 파싱하고,
받은 파트를 도착 시각이 아니라 **캡처 시각 간격**대로 표시한다.

| 항목 | 규칙 |
|---|---|
| 표시 시각 | `at = d0 + (ts − t0)`. 기준점 `(t0, d0)` 은 첫 파트의 캡처 시각과 `도착 시각 + 버퍼` |
| 버퍼 크기 | 1.2 s 로 시작. 최근 40 개 도착 간격의 최댓값 × 1.2 + 300 ms 로 키운다. 상한 5 s. 줄이지 않고 재연결 때 초기화 |
| 기준 재설정 | 파트 간격이 3 s 를 넘거나 표시 시각이 1.5 s 이상 지났을 때 |
| 정체 처리 | 8 s 동안 파트가 없으면 스트림을 끊고 2 s 뒤 다시 연결 |
| 박스 | 표시 중인 파트의 `X-Dets` 만 그린다. WebSocket 박스는 쓰지 않는다 |

동기화 스트림은 시연 뷰에서 쓴다. 스트림 좌상단 배지를 누르면 실시간 경로와 서로 바뀐다.

## 6. 조작 경로

조작은 두 통로로 나간다. **즉시 실행할 명령**은 ZMQ 이벤트로, **유지할 설정**은 DB 의
`runtime_state` 키-값으로 간다.

```mermaid
sequenceDiagram
    participant UI as 브라우저
    participant API as bd-api
    participant CTL as bd-control
    participant MCU as 제어보드
    participant REC as bd-recorder
    UI->>API: POST /api/control/ptz/move
    API->>CTL: PUB control.command.manual
    CTL->>MCU: hwlink 프레임
    Note over MCU: Pelco-D 프레임을 RS-485 로 중계
    CTL->>REC: PUB control.command
    Note over REC: control_commands 에 기록
    CTL-->>API: control.command
    API-->>UI: /ws/events
    UI->>API: POST /api/control/ptz/stop
    Note over UI,API: 버튼에서 손을 떼는 순간
```

`bd-control` 은 자동 추적의 표적 이벤트와 수동 명령을 같은 스레드에서 차례로 처리한다.
시리얼 포트의 소유자가 하나이므로 자동과 수동이 버스에서 충돌하지 않는다.

| 조작 | 엔드포인트 | 전달 | 안전 규칙 |
|---|---|---|---|
| PTZ 이동·정지 | `POST /api/control/ptz/move`, `/stop` | 이벤트 `kind=move/stop`, pan·tilt −63~63 | 버튼 release, `mouseleave`, `touchcancel` 이 모두 정지를 보낸다 |
| PTZ 줌 | `POST /api/control/ptz/zoom` | 이벤트 `kind=zoom` | 페이지가 1.5 s 뒤 정지를 예약한다 |
| 렌즈 조그 | `POST /api/control/stepper/jog` | 이벤트 `kind=step`, 한 번에 1000 하프스텝 | 누르는 동안 700 ms 마다 재전송. 떼면 방향 0(정지) |
| AF | `POST /api/control/focus/af` | 이벤트 `kind=af` | 진행 상태는 `af.status` 를 1 s 마다 읽는다. 90 s 갱신이 없으면 stale |
| 보드 비상 해제 | `POST /api/control/mcu/reset` | 이벤트 `kind=mcu_reset` | — |
| 레이저 모드 | `POST /api/control/laser-mode` | KV `laser_auto_mode`, `laser_manual_state` | `bd-control` 이 100 ms tick 에서 반영 |
| PTZ 자동 추적 | `POST /api/control/ptz-mode` | KV `ptz_auto_mode` | 기본값 `manual` |
| 튜닝 | `POST /api/control/tuning` | KV 13 개 | 모르는 키와 범위 밖 값은 400 |
| 종별 활성 | `POST /api/control/species-policy` | `species_active` 표 | 행이 없는 종은 활성 |
| 오디오 정책 | `POST /api/control/audio-policy` | KV 4 개 | 쿨다운 1~300 s |

화면의 상태는 서버가 쥔다. 버튼은 요청만 보내고, 화면은 서버 상태를 주기적으로 읽어 그린다.
두 사람이 다른 기기로 같은 장치를 보고 있어도 화면이 갈리지 않는다. AF 가 도는 중이면 누가
시작했든, 새로고침한 뒤에도 모든 화면에서 버튼이 잠긴다.

## 7. 상태 패널이 읽는 데이터

| 패널 | 데이터 원천 | 주기 |
|---|---|---|
| 서비스 바 | `GET /api/services` — 각 서비스가 5 s 마다 내는 `system.heartbeat`. 15 s 미수신이면 stale | 5 s |
| 헬스 바 | `GET /health` — DB 응답, WSBridge 실행, FrameSource 의 프레임 유무 | 10 s |
| 보드 상태 | `GET /api/mega/mcu` — `bd-control` 이 1 s 마다 보드 STATUS 를 `runtime_state['mcu.status']` 에 적는다 | 1 s |
| 레이저 명령 통계 | `GET /api/mega/status` — 최근 60 분의 `control_commands` 집계와 최근 10 건 | 10 s |
| 현재 세션 / 요약 카드 | `GET /api/sessions`, `/api/detections` (트랙 단위 개체 수), `/api/commands/stats` | 5 s |
| 방제 반응 시간 | `GET /api/reports/latency` | 조회 시, 자동 갱신 10 s |
| 일일 보고서 | `GET /api/reports/daily`, `/hourly` | 30 s |
| 최근 이벤트 클립 | `GET /api/clips` | 10 s |
| 라이브 이벤트 | `/ws/events` | push. 최근 100 건 유지 |

**보드 상태.** 끝단 스위치 4 개, 축별 fault, 비상 여부, 레이저 duty, 축 위치, PTZ 이동 여부,
링크 진단 카운터를 보여 준다. 값의 나이(`age_ms`)를 함께 표시하므로 "안 움직인다"는 문의를
통신, 비상 잠금, 끝단 셋 중 하나로 가른다.

**방제 반응 시간.** 구간을 고르면 그 안의 모든 "탐지 → 장치 응답" 사건을 표로 낸다. 기준
(2 초)을 넘은 행은 빨갛게, 종이 섞인 행은 노랗게 칠한다.

![방제 반응 시간 패널](./img/latency-laser-excerpt.png)

*2026-11-26 의 여섯 분 구간. 표 위 한 줄이 요약이다: 건수 · 기준 이내 비율 · 최대.*

**통합 시험.** `시험 시작` → `1차시 시작` … `10차시 시작`. 차시마다 서버가 설정을 바꾸고,
시험 파일을 재생시키고, 끝나면 원래 설정으로 되돌린다. 시험 도중 프로세스가 재시작하면
기동 시 설정부터 복구한다. 절차는 [`evaluation.md`](./evaluation.md), 결과는
[`results.md`](./results.md).

![통합 시험 — 비전 탐지 표](./img/trial-vision.png)

*차시가 끝날 때마다 한 줄씩 채워진다. 맨 아래가 합계 줄이다.*

**일일 보고서.** 날짜를 고르면 그 날의 종별 탐지 수, 종류별 제어 명령 수, 평균 응답, 쫓아냄
결과, 음향 이벤트 분포, 시간대별 막대를 낸다. 화면의 표는 같은 내용의 CSV 로 받는다.

![일일 보고서](./img/daily-report.png)

*막대는 시간대별 탐지 수다. 이 날은 오전부터 정오 무렵까지 재생 시험을 했다.*

## 8. API 묶음

전부 같은 프로세스가 낸다. 스트림과 `/health` 를 뺀 REST 는 `/api` 아래에 있다.

| 묶음 | 대표 경로 | 내용 |
|---|---|---|
| 스트림 | `/stream/preview.jpg`, `/stream/preview.mjpeg`, `/stream/sync.mjpeg`, `/ws/events` | 영상, 동기화 영상, 이벤트 |
| 수동 조작 | `/api/control/ptz/*`, `/api/control/stepper/jog`, `/api/control/focus/af`, `/api/control/mcu/reset` | 조작 패널 |
| 모드·정책 | `/api/control/ptz-mode`, `/laser-mode`, `/species-policy`, `/audio-policy`, `/tuning` | 방제 정책과 튜닝 |
| 조회 | `/api/sessions`, `/api/detections`, `/api/commands`, `/api/clips`, `/api/ontology` | 세션, 탐지, 명령, 클립, 종 목록 |
| 보고 | `/api/reports/daily`, `/hourly`, `/range`, `/latency`, `/audio-response` | 집계. `hourly` 를 뺀 넷에 `.csv` 변형 |
| 시험 | `/api/kolas/session/start`, `/next`, `/abandon`, `/api/kolas/trials` | 통합 시험 진행과 기록 |
| 녹화 | `/api/recorder/continuous`, `/api/control/evidence-session` | 기한부 연속 녹화, 증거 구간 태깅 |
| 음향 | `/api/audio/play`, `/stop`, `/volume`, `/api/mic/*`, `/ws/mic` | 재생, 마이크 레벨과 녹음 |
| 네트워크 | `/api/system/wifi/scan`, `/add`, `/apply`, `/saved`, `/status` | Wi-Fi 관리 |
| 진단 | `/health`, `/health/stream-probe`, `/api/services`, `/api/mega/*`, `/api/diag/bundle` | 상태, 원격 경로의 도착 간격을 재는 더미 multipart 스트림(파트마다 순번과 송신 시각), 진단 묶음 |

## 9. 인증

| 항목 | 방식 |
|---|---|
| 자격 | 공유 PIN 하나. 값과 서명 비밀은 환경 변수로만 주고 저장소에는 없다 |
| 세션 | 통과하면 `만료시각.서명` 형식의 쿠키를 발급한다. 서명은 HMAC-SHA256(비밀, 만료시각). 서버에 세션 저장소가 없다 |
| 쿠키 | `HttpOnly`, `SameSite=Lax`, 유효 24 시간 |
| 검증 | HTTP 는 미들웨어, WebSocket 은 handshake 에서 따로 검증한다. 서명 비교는 상수 시간 비교다 |
| 실패 응답 | `/api`, `/stream`, `/ws` 는 401 JSON, 페이지 요청은 `/login` 으로 303 |
| 잠금 | 같은 클라이언트의 연속 실패는 일정 시간 잠근다 |
| 기계 클라이언트 | 통합 시험의 재생 프로그램은 PIN 대신 전용 토큰 헤더로 인증한다 |

## 10. 단일 HTML 구조

- **빌드 단계가 없다.** 프런트엔드는 프레임워크와 번들러 없이 HTML 한 파일이다. 엣지
  장치에서 Node 도구 체인을 돌리지 않고, 서비스 이미지에 정적 파일 하나로 들어간다.
- **뷰 전환은 CSS 가 한다.** `body[data-view]` 속성 선택자가 패널의 표시와 그리드 배치를
  정한다. 라우팅과 컴포넌트 상태 관리가 필요 없다.
- **화면이 스스로 복구한다.** 프레임이 7 초 동안 없으면 폴링을 다시 시작하고 45 초면
  페이지를 reload 한다. 탭이 백그라운드일 때는 판정하지 않는다.

## 11. 성능과 확인된 동작

| 항목 | 값 | 조건 |
|---|---|---|
| 프레임 인코딩 | 프레임당 1 회 | 접속 수와 무관. 모든 클라이언트가 같은 JPEG 버퍼를 읽는다 |
| 동기화 스트림 프레임 크기 | 약 35 KB | 1280 폭 원본을 800 px, 품질 60 으로 |
| 서버 고정 지연 | 450 ms | 추론 종단 지연 약 130 ms |
| 원격 경로 | 요청 1 건 왕복 약 1.1 s | 터널 경유 실측. 동기화 스트림은 한 연결로 밀어내 이 왕복을 프레임마다 치르지 않는다 |

## 관련 문서

- [`results.md`](./results.md) — 이 화면들에 찍힌 측정값
- [`evaluation.md`](./evaluation.md) — 통합 시험의 절차와 판정
- [`control.md`](./control.md) — 조작 패널 뒤의 제어 계층
- [`messages.md`](./messages.md) — 이벤트와 토픽
- [`network.md`](./network.md) — Wi-Fi 패널, 원격 접속
- [`operations.md`](./operations.md) — 배포, heartbeat, 장치 복구
- [`architecture.md`](./architecture.md) — 프로세스 구성
