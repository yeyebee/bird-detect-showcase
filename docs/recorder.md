# Recorder — 이벤트 적재, 클립, 연속 녹화, 보존, 이관

bd-recorder 는 시스템의 기록 계층이다. 다른 프로세스가 발행한 이벤트를 SQLite 에
적재하고, 프레임을 mp4 로 남기고, 디스크를 상한 안에서 굴린다. Jetson 의 디스크는 롤링
버퍼로만 쓰고 장기 보관은 작업 PC 로 이관한다.

## 1. 개요

| 항목 | 사양 |
|---|---|
| 입력 (이벤트) | ZeroMQ SUB — `perception.detection`, `perception.track_lost`, `control.command`, `audio.event` |
| 입력 (프레임) | `frame.ready` 알림 + POSIX 공유 메모리 링 (BGR 1280×720, 5 fps) |
| 출력 (DB) | SQLite WAL `/data/db/main.sqlite`, 스키마 v11 |
| 출력 (영상) | `/data/clips/` 이벤트 클립, `/data/clips/continuous/` 연속 녹화 세그먼트 |
| 이벤트 클립 | 트리거 전 150 프레임 + 후 300 프레임 |
| 연속 녹화 | 300 s 세그먼트, H.264 (libx264, CRF 26, GOP 10 s) |
| 보존 | 7 일 초과 삭제 + 총 80 GB 상한, 600 s 주기 스윕 |
| 이관 | 작업 PC 가 하루 한 번 가져간다. 크기 + MD5 검증 뒤 원격 삭제 |
| 용량 | 720p · 5 fps 에서 약 285 MB/h, 7 일 약 48 GB |

## 2. 구성 요소

| 계층 | 부품·라이브러리 | 설정 |
|---|---|---|
| 메시지 | ZeroMQ SUB 소켓 1 개에 발행자 5 곳 connect, msgpack | perception 5557, control 5558, capture 5559, audio 5560, api 5562 |
| 프레임 | `multiprocessing.shared_memory` 링 (capture 소유, 8 슬롯) | 프레임마다 attach → 복사 → close |
| DB | SQLite 3, `bd_storage.Repository` | `journal_mode=WAL`, `synchronous=NORMAL`, `foreign_keys=ON`, `busy_timeout=5000`, autocommit |
| 인코더 | ffmpeg 서브프로세스, libx264 | preset veryfast, CRF 26, tune zerolatency, yuv420p, `+faststart` |
| 인코더 폴백 | OpenCV `VideoWriter` (`mp4v`) | ffmpeg 또는 지정 인코더가 없을 때 |
| 이관 | OpenSSH `ssh`/`scp`, `md5sum`, PowerShell `Get-FileHash` | Windows 작업 스케줄러, 매일 1 회 |

배포 인자와 기본값 (`infra/jetson/compose.jetson.yaml`, 괄호는 값을 바꾸는 환경변수):

| 인자 | 기본값 | 의미 |
|---|---|---|
| `--clips-out-dir` | `/data/clips` | 지정하면 프레임 링과 클립 기능이 켜진다 |
| `--clips-encoder` (`BD_CLIPS_ENCODER`) | `libx264` | ffmpeg `-c:v` 값 |
| `--clips-fps` (`BD_CLIPS_FPS`) | 15 | 이벤트 클립의 mp4 프레임률, 연속 녹화의 fps 초기값 |
| `--clips-retention-days` (`BD_CLIPS_RETENTION_DAYS`) | 7 | 0 이면 기간 규칙 없음 |
| `--clips-max-gb` (`BD_CLIPS_MAX_GB`) | 80 | 0 이면 용량 규칙 없음 |
| `--continuous-segment-sec` (`BD_CONTINUOUS_SEGMENT_SEC`) | 300 | 세그먼트 길이 |
| `--continuous-always` (`BD_CONTINUOUS_ALWAYS`) | 0 | 1 이면 기동 즉시 상시 녹화 |

## 3. 아키텍처

```mermaid
flowchart LR
    PER["perception 5557"] -->|"perception.detection<br/>perception.track_lost"| SUB
    CTL["control 5558"] -->|"control.command"| SUB
    AUD["audio 5560<br/>api 5562"] -->|"audio.event"| SUB
    CAP["capture 5559"] -->|"frame.ready"| SUB
    subgraph REC["bd-recorder (단일 스레드 루프)"]
        SUB["ZMQ SUB<br/>poll 100 ms"] --> DSP["dispatch"]
        DSP --> HND["RecorderHandlers<br/>INSERT"]
        DSP --> CHS["ChaseWatcher"]
        DSP --> CLP["ClipRecorder<br/>ring 150 + after 300"]
        DSP --> CON["ContinuousRecorder<br/>300 s 세그먼트"]
        PRD["주기 작업<br/>1 s KV 조회, 600 s 보존 스윕"]
    end
    SHM[("공유 메모리 링<br/>8 슬롯")] -.->|"프레임마다 attach"| DSP
    HND --> DB[("SQLite WAL")]
    CHS --> DB
    CLP --> ENC["ffmpeg libx264"]
    CON --> ENC
    ENC --> FS[("/data/clips")]
    PRD --> FS
    PRD --> DB
    FS -->|"scp, 크기 + MD5 검증"| PC["작업 PC 보관"]
```

| 모듈 | 책임 |
|---|---|
| `pipeline.py` | SUB 루프, 이벤트 dispatch, 클립 트리거 판정, 주기 작업 |
| `handlers.py` | 이벤트 → 테이블 컬럼 매핑과 시각 규약 |
| `clips.py` | 프레임 링, 진행 중 클립 관리, mp4 저장, `clips` 행 기록 |
| `continuous.py` | fps 실측, 세그먼트 교체, 기한 관리 |
| `encoder.py` | `VideoSink` 프로토콜 (`write` / `release` / `isOpened`) 과 ffmpeg 구현 |
| `retention.py` | 기간·용량 스윕 (순수 함수, 파일 시스템만 다룬다) |
| `chase.py` | 방제 명령과 `track_lost` 의 매칭 |
| `bd_storage` | 스키마 마이그레이션, DAO |

recorder 는 스레드 하나로 돈다. 루프 한 바퀴는 주기 작업 확인 → 100 ms poll → 이벤트
1 건 처리다. 이벤트 한 건의 처리 예외는 그 자리에서 잡아 오류 카운터만 올리고 루프는
계속 돈다. DB 쓰기 한 건의 실패가 기록 계층 전체를 멈추지 않는다.

## 4. 메커니즘

### 4.1 이벤트 → SQLite

| 토픽 | 이벤트 | 테이블 | 부가 동작 |
|---|---|---|---|
| `perception.detection` | `DetectionEvent` | `detections` | 유해조류면 클립 트리거 |
| `control.command` | `CommandLog` | `control_commands` | 레이저 명령이면 클립 트리거, 방제 결과 감시 시작 |
| `perception.track_lost` | `TrackLostEvent` | `control_commands.chase_outcome` 갱신 | — |
| `audio.event` | `SoundEvent` | `sound_events` | `predator_sound` 면 클립 트리거 |
| `frame.ready` | `FrameReadyEvent` | (없음) | 프레임 링, 연속 녹화에 공급 |

- recorder 는 기동할 때 `sessions` 행 하나를 만들고, 종료할 때 종료 시각과 유해·비유해
  탐지 수를 채워 닫는다. 이벤트에 `session_id` 가 없으면 이 세션에 붙인다.
- 탐지는 종 활성 여부와 무관하게 전부 적재한다. 종별 정책(`species_active`)은 클립
  트리거와 방제에만 적용한다.
- 스키마는 `schema_version` 테이블과 단조 증가 버전으로 관리하고 DB 를 열 때 자동으로
  올린다. 컬럼 추가 마이그레이션은 컬럼 존재를 확인하고 버전 행을 `INSERT OR IGNORE`
  로 넣는다. recorder, api, control 이 동시에 기동해 같은 마이그레이션을 달려도 안전하다.
- 그 밖의 테이블: `clips`, `species_active`, `runtime_state` (KV), `fusion_matches`,
  `non_event_observations`.

시각 규약:

| 대상 | 컬럼 | 시계 | 채우는 값 |
|---|---|---|---|
| `detections`, `sound_events` | `ts_ns` | epoch ns | recorder 가 INSERT 하는 시각 |
| `control_commands` | `command_ts_ns`, `execution_ts_ns` | epoch ns | bd-control 이 기록한 명령 발행 시각, 제어보드 응답 시각 |
| `sessions` | `start_ts_ns`, `end_ts_ns` | epoch ns | recorder 기동, 종료 |
| `clips` | `start_ts_ns`, `end_ts_ns` | 프레임 타임스탬프 (capture 의 CLOCK_MONOTONIC ns) | 첫 프레임, 마지막 프레임 |
| 연속 세그먼트 파일명 | `cont_YYYYMMDD_HHMMSS.mp4` | 벽시계 | 세그먼트를 연 시각 |

메시지의 `ts_ns` 는 CLOCK_MONOTONIC 이고 지연 측정에 쓴다. DB 의 이벤트 시각은 날짜
범위 조회(일일 보고서, 반응 시간 집계)를 위해 epoch ns 로 통일한다. `command_ts_ns` 가
2020-01-01 보다 이르면 epoch 가 아닌 것으로 보고 수신 시각으로 바꿔 적는다.

방제 결과 (`chase_outcome`): 트랙 ID 가 붙은 레이저 명령이 오면 그 트랙을 감시한다.
10 초 안에 같은 트랙의 `track_lost` 가 오면 `success`, 오지 않으면 `still_present` 다.
갱신은 `chase_outcome IS NULL` 인 행에만 적용해 한 번만 기록된다.

### 4.2 이벤트 클립

`ClipRecorder` 는 최근 프레임을 고정 길이 링에 두고, 트리거가 오면 링의 스냅샷에 이후
프레임을 이어 붙여 mp4 한 개로 저장한다.

| 파라미터 | 값 | 비고 |
|---|---|---|
| 트리거 전 버퍼 | 150 프레임 (`deque(maxlen=150)`) | 5 fps 캡처에서 30 초 분량 |
| 트리거 후 수집 | 300 프레임 | 5 fps 캡처에서 60 초 분량 |
| 쿨다운 | 2.0 s, 키 단위 | 같은 키의 재트리거 억제 |
| 저장 토글 | `runtime_state.recorder.clips_enabled` (기본 꺼짐, TTL 2 s) | 대시보드의 증거 세션이 켜고 끈다 |
| 파일명 | `clip_<start_ts_ns>_<trigger_type>_t<키>.mp4` | |

트리거 규칙:

| `trigger_type` | 조건 | 쿨다운 키 | `clips` 의 FK |
|---|---|---|---|
| `harmful_detection` | `stable_class` (없으면 `class_name`) 가 `harmful_bird` 이고 그 종이 활성 | `track_id` | `detection_id` |
| `laser_fire` | `command_type` 이 `LASER` 로 시작 | `-control_command_id` | `control_command_id` |
| `predator_sound` | `SoundEvent.class_name` 이 `predator_sound` | `-sound_event_id` | `sound_event_id` |
| `uncertainty` (옵션) | 신뢰도가 `[--uncertainty-low, 0.6)` 구간. 인자를 주지 않으면 꺼짐 | `track_id` | `detection_id` |

동작:

1. `frame.ready` 마다 공유 메모리에 attach 해 프레임을 한 번 복사하고 close 한다.
   복사본은 링과 진행 중인 모든 클립이 참조로 공유한다.
2. 트리거가 오면 링의 현재 내용을 스냅샷으로 잡고 남은 수집 프레임 수를 300 으로 둔다.
   여러 클립이 동시에 진행될 수 있다.
3. 프레임이 들어올 때마다 진행 중인 클립에 붙이고, 남은 수가 0 이 되면 인코더로 쓰고
   `clips` 행을 넣는다 (`start_ts_ns` 는 링의 가장 오래된 프레임, `size_bytes` 는 파일 크기).
4. 종료 시에는 진행 중인 클립을 그때까지의 프레임으로 마감한다.

설계 규칙:

- **링은 저장 토글과 무관하게 항상 유지한다.** 토글을 켠 직후의 트리거도 트리거 전
  구간을 갖는다. DB 적재도 토글과 무관하다.
- **공유 메모리 핸들을 캐시하지 않는다.** capture 가 재시작하면 같은 이름의 공유
  메모리가 새로 만들어진다. 프레임마다 attach 하므로 recorder 는 재시작 없이 새 링을
  따라간다. 5 fps 에서 attach 비용은 보이지 않는다.
- **명령·음향 트리거의 키는 행 ID 의 음수다.** 영상 트랙 ID 와 충돌하지 않고, 명령과
  재생 한 건마다 클립 하나가 남는다.

### 4.3 연속 녹화

트리거 없이 모든 프레임을 세그먼트 mp4 로 남긴다. 이벤트 클립에는 "탐지되지 않은 구간"
이 없으므로, 재현율 평가와 재학습 데이터는 연속 녹화에서 나온다.

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Probing: 기한 설정, 첫 시작
    Probing --> Recording: 12 프레임 수집, fps 확정
    Recording --> Recording: 세그먼트 300 s 경과, 파일 교체
    Recording --> Idle: 기한 경과 또는 중단
    Probing --> Idle: 기한 경과 또는 중단
    Idle --> Recording: 기한 재설정, fps 확정 상태
```

제어:

| 방식 | 인터페이스 | 동작 |
|---|---|---|
| 기한부 | `POST /api/recorder/continuous {"minutes": N}` (1 ~ 10,080) | 종료 시각을 KV `recorder.continuous_until_ts_ns` 에 쓴다. 진행 중이면 기한 갱신 |
| 중단 | `DELETE /api/recorder/continuous` | KV 를 0 으로. 상시 모드에서는 409 |
| 상태 | `GET /api/recorder/continuous` | 기한, 남은 시간, 세그먼트 수, 용량, 디스크 여유 |
| 상시 | `--continuous-always 1` | 기동 즉시 시작. 멈춰 있으면 다음 1 초 조회에서 재개. API 로는 끌 수 없다 |

recorder 는 KV 를 1 초마다 읽는다. API 와 recorder 사이의 제어 채널은 DB 한 줄이고,
두 프로세스 사이에 별도 RPC 가 없다. 기한 판정은 프레임 타임스탬프가 아니라 벽시계로
한다. 프레임이 오지 않아도 기한에 맞춰 닫힌다.

- **프레임률은 실측한다.** 첫 12 프레임의 타임스탬프 간격 중앙값 `med` 로
  `fps = clamp(round(1e9 / med, 2), 1, 60)` 을 정한다. 재생 속도가 실시간과 일치한다.
  측정하는 동안의 12 프레임은 버퍼에 두었다가 첫 세그먼트에 함께 쓴다. 앞부분이
  잘리지 않는다. 측정에 실패하면 `--clips-fps` 값을 쓴다.
- 세그먼트는 프레임 타임스탬프 기준으로 시작 후 300 s 가 지나면 닫고 새로 연다. 닫을
  때 `clips` 행 (`trigger_type = 'continuous'`) 을 넣는다. 대시보드의 클립 패널과 보존
  스윕이 이벤트 클립과 같은 방식으로 다룬다.
- 파일은 세그먼트를 닫을 때 완결된다. 프로세스가 비정상 종료해도 이미 닫힌 세그먼트는
  온전하고, 손실 범위는 열려 있던 세그먼트 한 개(최대 5 분)다.

### 4.4 인코더

```python
# apps/recorder/src/bd_recorder/encoder.py (발췌, 정리)
gop = max(1, round(fps * gop_sec))                  # gop_sec = 10.0 → 5 fps 에서 50 프레임
cmd = ["ffmpeg", "-hide_banner", "-loglevel", "error", "-nostdin", "-y",
       "-f", "rawvideo", "-pix_fmt", "bgr24", "-s", f"{width}x{height}",
       "-r", f"{fps:g}", "-i", "-", "-an", "-c:v", encoder]
if encoder.startswith("libx264"):
    cmd += ["-preset", preset, "-crf", str(crf), "-tune", "zerolatency"]   # veryfast, 26
else:
    cmd += ["-b:v", f"{bitrate_kbps}k"]                                     # 1500
cmd += ["-g", str(gop), "-pix_fmt", "yuv420p", "-movflags", "+faststart", str(path)]
```

| 항목 | 값 | 근거 |
|---|---|---|
| 레이트 제어 | CRF 26 (libx264), 그 외 인코더는 1500 kbit/s | libx264 는 품질 기준, 다른 인코더는 고정 비트레이트 |
| GOP | 10 s (`round(fps × 10)`) | 5 fps 의 정적인 장면은 키프레임이 용량의 대부분이다. GOP 2 s 대비 약 30% 절감 |
| 프리셋 | veryfast | recorder 와 ffmpeg 합계가 코어 하나의 약 30% (720p · 5 fps) |
| 출력 | mp4, yuv420p, `+faststart`, 오디오 없음 | 브라우저에서 바로 재생 |
| 가용성 확인 | `ffmpeg -h encoder=<이름>` 을 한 번 조회해 캐시 | 없는 인코더로 프로세스를 띄우지 않는다 |
| 종료 | stdin 을 닫고 30 s 까지 대기, 초과하면 kill | trailer 기록 보장 |

인코딩은 CPU 에서 한다. recorder 는 공용 슬림 Python 이미지에 든 ffmpeg 를 그대로
쓴다. 인코더는 `VideoSink` 프로토콜 뒤에 있고 `--clips-encoder` 문자열 하나로 바꾼다.
이벤트 클립과 연속 녹화가 같은 writer 를 쓴다.

### 4.5 보존 정책

600 초마다 `/data/clips` 아래의 영상 파일(`.mp4` `.mkv` `.avi`, 하위 디렉토리 포함)을
mtime 오름차순으로 훑는다. 두 규칙을 순서대로 적용한다.

```python
# apps/recorder/src/bd_recorder/retention.py (발췌, 정리)
files = sorted(videos(root), key=mtime)             # 오래된 순
keep = []
for p, mtime, size in files:                        # 규칙 1: 기간
    if is_protected(p):
        keep.append((p, mtime, size))
    elif max_age_sec is not None and now - mtime > max_age_sec:
        delete(p)
    else:
        keep.append((p, mtime, size))

if max_total_bytes is not None:                     # 규칙 2: 총용량
    total = sum(size for _, _, size in keep)
    for p, mtime, size in keep:                     # 오래된 순
        if total > max_total_bytes and not is_protected(p):
            delete(p)
            total -= size
```

| 항목 | 값 |
|---|---|
| 기간 상한 | 7 일 (mtime 기준) |
| 용량 상한 | 80 GB (80 × 10⁹ 바이트). 보호 파일도 합계에 포함 |
| 보호 | `clips.tagged = 1` 인 행의 파일은 두 규칙에서 제외 |
| DB 정리 | 지운 파일의 행 + 디스크에 파일이 없는 행(`tagged = 0`)을 함께 삭제 |
| 일괄 삭제 | `DELETE FROM clips WHERE file_path IN (...)` 500 개 단위, `idx_clips_file_path` 인덱스 |

설계 규칙:

- **스윕은 recorder 루프 안에서 돈다.** 그래서 스윕 한 번이 짧아야 한다. 행 삭제는
  경로 목록으로 일괄 처리하고 경로 컬럼에 인덱스를 둔다 (스키마 v9). 경로 조건 삭제가
  건마다 전체 스캔이 되는 O(n²) 를 피한다.
- **삭제 정책은 한 곳에만 둔다.** 클립 디렉토리의 파일을 지우는 주체는 recorder 의
  보존 스윕과, 검증을 마친 이관 스크립트뿐이다. 별도의 타이머 기반 정리는 두지 않는다.
- **파일과 행을 같은 스윕에서 맞춘다.** 이관 스크립트는 파일만 지우고 DB 를 건드리지
  않는다. 남은 행은 다음 스윕(최대 10 분)이 정리한다.

### 4.6 PC 이관

```mermaid
sequenceDiagram
    participant PC as 작업 PC
    participant J as Jetson
    participant R as recorder
    PC->>J: ssh 접속 확인, 경로 선택
    PC->>J: 닫힌 세그먼트 목록 요청
    J-->>PC: 파일별 mtime, 크기, MD5
    loop 세그먼트마다
        PC->>J: scp 복사, 상한 6000 kbit/s
        PC->>PC: 크기 비교, MD5 비교
    end
    PC->>J: 검증 통과분 일괄 삭제
    R->>R: 다음 보존 스윕이 파일 없는 clips 행 삭제
```

| 규칙 | 값 | 목적 |
|---|---|---|
| 대상 | `continuous/*.mp4` 중 mtime 이 2 분 지난 것, 오래된 순 | 쓰는 중인 세그먼트 제외 |
| 원격 해시 | 목록 단계에서 `md5sum` 을 한 번에 계산 | 파일당 ssh 왕복 0 회 |
| 전송 | `scp -l 6000`, 파일 사이 2 s 휴지 | 대시보드 스트림과 회선을 나눠 쓴다 |
| 검증 | 크기 일치 → MD5 일치 | 둘 다 통과한 파일만 삭제 목록에 오른다 |
| 불일치 | 로컬 사본을 지우고 원격은 그대로 둔다 | 다음 실행이 다시 가져온다 |
| 기존 사본 | 크기와 MD5 가 같으면 재전송 생략 | 재실행이 idempotent 하다 |
| 끊김 처리 | `ServerAliveInterval=15`, `ServerAliveCountMax=3`. 연속 복사 실패 5 회면 중단 | 죽은 연결을 45 초 안에 끊고 다음 실행에 잇는다 |
| 원격 삭제 | 검증 통과분을 실행 끝에 ssh 한 번으로 삭제 | 삭제 왕복 최소화 |
| 접속 경로 | LAN 우선 (8 s), 실패하면 터널 (25 s). `-LanOnly` 로 터널 제외 | 종량제 회선 보호 |
| 스케줄 | 매일 1 회, 실행 제한 8 시간, 중복 실행 금지 | Windows 작업 스케줄러 |

보장하는 성질: **원격 파일은 로컬 사본의 크기와 MD5 가 원본과 일치한 뒤에만 지운다.**
전송이 중간에 끊겨도 원본은 남고, 이미 받은 파일은 다음 실행에서 재전송 없이 검증과
삭제만 한다. 이관이 며칠 밀려도 Jetson 쪽은 보존 스윕이 80 GB 안에서 지킨다.

## 5. 용량 산정과 확인된 동작

측정 조건: 1280×720, 5 fps, libx264 CRF 26 veryfast, 논을 향한 고정 화각.

| 항목 | GOP 10 s (운영) | GOP 2 s |
|---|---|---|
| 5 분 세그먼트 | 23.7 MB | — |
| 시간당 | 약 285 MB | 약 404 MB (1 시간, 12 세그먼트 실측) |
| 하루 | 약 6.8 GB | 약 9.7 GB |
| 7 일 (168 시간) | 약 48 GB | 약 68 GB |
| 평균 비트레이트 | 약 0.63 Mbit/s | 약 0.90 Mbit/s |

| 산정 | 값 |
|---|---|
| 80 GB 로 담는 시간 | 약 280 시간 (11.7 일). 평상시에는 7 일 규칙이 먼저 작동하고 80 GB 는 상한선이다 |
| 하루치 이관 시간 | 6.8 GB ÷ 6 Mbit/s ≈ 2.5 시간 (실행 제한 8 시간 안) |

단위 테스트(`apps/recorder/tests/`)가 고정하는 동작: 같은 이름으로 다시 만들어진 공유
메모리 추종, INSERT 실패 격리, 인코더 폴백, 세그먼트 교체와 `clips` 행 기록, fps 확정 전
버퍼링, 기간·용량 규칙과 보호 파일, 쿨다운과 겹치는 클립, 명령 시각의 epoch 판정.

연속 녹화 세그먼트는 오프라인 재추론의 입력이다. 프레임에서 28×30 px 안팎으로 지나간
까치를 같은 가중치의 입력 640 엔진과 입력 1280 엔진으로 다시 추론해 비교했고, 입력
1280 엔진이 이 새를 탐지했다. 추론 지연은 p50 22 ms → 67 ms 로 5 fps 예산(200 ms)
안이다. 이 비교가 운영 엔진을 입력 1280 으로 정한 근거다.

![같은 프레임의 640 입력과 1280 입력](./img/input-640-vs-1280.jpg)

*연속 녹화 세그먼트의 한 프레임. 탐지가 없던 구간이라 이벤트 클립에는 없는 장면이다.*

## 관련 문서

- [`architecture.md`](./architecture.md) — recorder 의 위치, 스키마 버전 이력
- [`messages.md`](./messages.md) — 이벤트 스키마와 공유 메모리 규약
- [`audio.md`](./audio.md) — `sound_events` 를 만드는 쪽
- [`evaluation.md`](./evaluation.md) — 녹화본 기반 평가 도구
- [`operations.md`](./operations.md) — 데이터 위치와 배포
- [`hardware.md`](./hardware.md) — 부품 구성
