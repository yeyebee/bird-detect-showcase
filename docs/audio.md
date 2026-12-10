# Audio — 음향 분류와 천적음 재생

마이크 입력을 1 초 단위로 분류해 유해조류의 울음을 종까지 가려내고, 종에 맞는 천적음을
스피커로 재생하는 경로다. 분류는 bd-audio 컨테이너가, 재생 판정과 재생은 bd-api 안의
AudioBridge 가 맡는다. 영상 탐지도 같은 AudioBridge 를 거쳐 천적음을 낸다.

## 1. 개요

| 항목 | 사양 |
|---|---|
| 입력 | USB 오디오 어댑터의 모노 마이크, 16 kHz float32 `[-1.0, 1.0]` |
| 분석 창 | 1 s (16,000 샘플), 홉 1 s (겹침 없음) |
| 특징 추출 | YAMNet (TFLite, CPU) → 1024 차원 임베딩, 시간축 평균 풀링 |
| 분류 | Dense head 1024 → 256 → 12 클래스 (ONNX, onnxruntime CPU) |
| 판정 | top-1 신뢰도 임계값 0.5, 12 라벨 → `SoundClass` 4 종 |
| 출력 이벤트 | `SoundEvent` — ZeroMQ 토픽 `audio.event` (msgpack) |
| 반응 | 종별 천적음 재생 (ffmpeg → ALSA), 종별 쿨다운 30 s |
| 저장 | SQLite `sound_events` (recorder 가 적재) |
| 반응 시간 | 울음 분류 → 재생 시작 평균 14 ms, 최대 25 ms ([§5](#5-성능확인된-동작)) |

## 2. 구성 요소

| 계층 | 부품·라이브러리 | 설정 |
|---|---|---|
| 하드웨어 | USB 오디오 어댑터 (GeneralPlus) | 모노 마이크 입력, 3.5 mm 출력 → 액티브 스피커 |
| 캡처 공유 | ALSA `dsnoop` + `plug` | slave 48 kHz · 1 ch · period 1024 · buffer 4096, `plug` 가 16 kHz 로 리샘플 |
| 캡처 API | PortAudio (`sounddevice.InputStream`) | 16 kHz · 1 ch · float32 · blocksize 16,000 |
| 임베딩 모델 | YAMNet TFLite (`tflite-runtime`) | 가중치 고정, 출력 3 개(scores 521, embeddings 1024, spectrogram) 중 embeddings 사용 |
| 분류 head | ONNX opset 13 (`onnxruntime`, `CPUExecutionProvider`) | 입력 `(1, 1024)`, 출력 softmax 12 |
| 재생 | `ffmpeg -re -i <파일> -f alsa <장치>` | 동시 재생 1 개, 출력 장치는 `BD_AUDIO_OUT_DEVICE` |
| 메시지 | ZeroMQ PUB/SUB + msgpack | bd-audio PUB 5560, AudioBridge PUB 5562 |

모델 파일은 `/data/models/` 의 `yamnet_base.tflite`, `yamnet-head.onnx`,
`yamnet-labels.txt` 세 개다. 백엔드 기본값 `auto` 는 세 파일이 모두 있으면 YAMNet
백엔드를, 하나라도 없으면 mock 분류기를 고른다.

Head 학습 설정 (`infra/training/train_yamnet.py`):

| 항목 | 값 |
|---|---|
| 구조 | `Input(1024)` → `Dense(256, ReLU)` → `Dropout(0.3)` → `Dense(12, softmax)` |
| 최적화 | Adam, lr 1e-3, sparse categorical cross-entropy |
| 학습 | 25 epoch, batch 64, 검증 분할 15% (인덱스 해시로 결정론적 분할) |
| 구간 조건 | 0.3 s 미만 제외, 15,600 샘플 (0.975 s) 미만 제외 |
| 내보내기 | head 만 ONNX 로 변환. YAMNet 은 추론 시 TFLite 로 따로 올린다 |

YAMNet 본체는 고정하고 head 만 학습한다. 학습 대상은 26 만 개 남짓의 가중치이고, 추론은
CPU 에서 돈다. GPU 는 비전 추론이 전용으로 쓴다. `tflite-runtime` 이 numpy 1.x ABI 를
요구하므로 공용 이미지의 numpy 는 2 미만으로 고정한다.

## 3. 아키텍처

```mermaid
flowchart LR
    MIC["USB 마이크<br/>48 kHz mono"] --> DSN["ALSA dsnoop + plug<br/>16 kHz 리샘플"]
    DSN --> SRC
    subgraph AUD["bd-audio 컨테이너"]
        SRC["SoundDeviceSource<br/>1 s 청크, 큐 8"]
        CLS["YAMNetOnnxClassifier<br/>YAMNet TFLite + head ONNX"]
        PIPE["AudioPipeline<br/>임계값, debounce, probe"]
        SRC --> CLS --> PIPE
    end
    PER["bd-perception"] -->|"perception.detection 5557"| BRG
    PIPE -->|"audio.event 5560"| BRG
    PIPE -->|"audio.event 5560"| REC
    subgraph API["bd-api 컨테이너"]
        BRG["AudioBridge 스레드<br/>gate, 쿨다운, 자기 소리 차단"]
        PLY["play_sound<br/>단일 슬롯 ffmpeg"]
        BRG --> PLY
    end
    PLY --> SPK["ALSA 출력<br/>액티브 스피커"]
    BRG -->|"audio.event 5562<br/>predator_sound"| REC["bd-recorder"]
    REC --> DB[("SQLite<br/>sound_events")]
```

| 모듈 | 위치 | 책임 |
|---|---|---|
| `SoundDeviceSource` | `apps/audio/.../source.py` | PortAudio 콜백 → 큐 → 1 s 청크 산출 |
| `YAMNetOnnxClassifier` | `apps/audio/.../classifier.py` | 청크 → `SoundDecision` (클래스, 신뢰도, 종, 원본 라벨, RMS, peak) |
| `AudioPipeline` | `apps/audio/.../pipeline.py` | 임계값, debounce, probe, `SoundEvent` 발행 |
| `AudioBridge` | `apps/api/.../audio_bridge.py` | 두 토픽 구독, gate 평가, 재생 요청, `predator_sound` 발행, 통계 |
| `play_sound` | `apps/api/.../routes/audio_out.py` | 파일명 검증, 단일 슬롯 재생 프로세스 관리 |
| `self_sound` | `apps/api/.../self_sound.py` | 자기 소리 차단 창 계산. 반응과 집계가 공유 |

분류와 재생을 서로 다른 프로세스에 둔다. 재생은 대시보드의 수동 재생 API 와 같은
재생 슬롯을 써야 하므로 bd-api 안에 있다. AudioBridge 는 asyncio 가 아니라 별도
daemon 스레드에서 SUB 소켓을 100 ms 주기로 poll 한다.

`SoundEvent` 데이터 계약:

| 필드 | 채우는 쪽 | 내용 |
|---|---|---|
| `class_name` | 양쪽 | `harmful_call` `safe_call` `mechanical` `other` (분류 결과), `predator_sound` (재생 알림) |
| `confidence` | 양쪽 | head top-1 확률. probe 는 0.0, 재생 알림은 1.0 |
| `species` | 양쪽 | 분류된 종 키, 또는 재생한 천적음의 대상 종 |
| `raw_label` `raw_rms` `raw_peak` | bd-audio | head 원본 top-1 라벨, 청크 RMS, 최대 진폭 |
| `trigger_source` `trigger_track_id` | AudioBridge | 재생을 일으킨 경로 (`vision` / `audio`) 와 영상 트랙 ID |

## 4. 메커니즘

### 4.1 캡처

- PortAudio 콜백이 16,000 샘플 블록을 모노 float32 로 복사해 큐에 넣고, 메인 루프가
  꺼내 분류한다. 블록 크기와 청크 크기가 같아 재정렬 없이 1:1 로 전달된다.
- 큐 길이는 8 이다. 가득 차면 가장 오래된 청크를 버리고 새 청크를 넣는다(drop-oldest).
  분류가 밀려도 지연이 누적되지 않고 최신 소리를 본다.
- 마이크는 `dsnoop` 을 거쳐 연다. bd-audio 의 상시 캡처와 bd-api 의 마이크 테스트가
  같은 장치를 동시에 읽는다. 두 컨테이너는 `ipc: host` 로 띄운다.

### 4.2 특징 추출과 분류

```python
# apps/audio/src/bd_audio/classifier.py (발췌, 정리)
def classify(self, samples) -> SoundDecision:
    pcm = samples.astype(np.float32)                 # mono, 16 kHz
    if pcm.shape[0] < 15600:                         # YAMNet 최소 입력 0.975 s → zero-pad
        pcm = np.concatenate([pcm, np.zeros(15600 - pcm.shape[0], np.float32)])
    yamnet.resize_tensor_input(inp, [pcm.shape[0]])  # 가변 길이 입력
    yamnet.allocate_tensors(); yamnet.set_tensor(inp, pcm); yamnet.invoke()
    emb = yamnet.get_tensor(emb_out)                 # (T, 1024)
    pooled = emb.mean(axis=0, keepdims=True)         # (1, 1024) 시간축 평균
    probs = head.run(None, {head_input: pooled})[0][0]   # (12,) softmax
    top = int(np.argmax(probs))
    sound_class, species = self._label_to_class(labels[top])
    return SoundDecision(sound_class, float(probs[top]), species, raw_label=labels[top],
                         raw_rms=float(np.sqrt(np.mean(pcm ** 2))),
                         raw_peak=float(np.max(np.abs(pcm))))
```

풀링은 학습(라벨 구간)과 추론(1 초 청크)이 같은 시간축 평균이다. `yamnet-labels.txt` 의
줄 순서가 곧 softmax 인덱스라, 라벨 집합을 바꿔 재학습하면 파일 교체만으로 반영된다.

### 4.3 판정 규칙

라벨 12 개를 `SoundClass` 로 묶는다. 방제에 쓰는 것은 `harmful_call` 뿐이다.

| 학습 라벨 | `SoundClass` | `species` | 천적음 |
|---|---|---|---|
| `crow` `magpie` `pigeon` `sparrow` | `harmful_call` | 라벨 그대로 | 종별 재생 |
| `machinery` `vehicle` | `mechanical` | 없음 | 없음 |
| `others` `human_voice` `wind` `rain` `insects` `silence` | `other` | 없음 | 없음 |

`bulbul`(→ `harmful_call`), `safe_bird` 계열(→ `safe_call`), `drone`(→ `mechanical`)
매핑은 코드에 예약돼 있다. 해당 라벨이 든 head 를 올리면 코드 변경 없이 동작한다.

청크마다 신뢰도 임계값(0.5), debounce(1.0 s), probe 주기(5.0 s)를 아래 순서로 적용한다.

```python
# apps/audio/src/bd_audio/pipeline.py (발췌, 정리)
decision = classifier.classify(chunk)
now = time.monotonic_ns()
is_probe = False
if decision.confidence < threshold:                  # 0.5
    if now - last_probe < probe_interval:            # 5 s
        suppressed += 1; return
    last_probe = now; is_probe = True                # 임계값 미달이어도 주기 발행
else:
    last = last_pub.get(decision.class_name)         # 키 = SoundClass
    if last is not None and now - last < debounce:   # 1.0 s
        suppressed += 1; return
publish(SoundEvent(class_name=decision.class_name, species=decision.species,
                   confidence=0.0 if is_probe else decision.confidence,
                   raw_label=..., raw_rms=..., raw_peak=...))
if not is_probe:
    last_pub[decision.class_name] = now
```

- **debounce 키는 `SoundClass` 다.** 같은 클래스의 연속 발행 간격은 1 초 이상이고,
  클래스가 바뀌면 즉시 발행한다.
- **`others` 는 `other` 로 묶는다.** 새가 아닌 소리를 높은 확률로 흡수하는 라벨이다.
  `harmful_call` 과 debounce 키가 분리되어 직후의 실제 울음 이벤트가 억제되지 않는다.
  영상 쪽 `others` 는 "종은 모르지만 새" 라는 뜻이라 방제 대상이고, 음향 쪽만 제외한다.
- **probe 로 무음과 고장을 구분한다.** 조용한 환경에서도 5 초마다 원본 라벨·RMS·peak 가
  실린 이벤트가 나온다. probe 가 끊기면 캡처가 멈춘 것이다. probe 는 `confidence = 0.0`
  으로 표시되어 재생 gate 와 집계에서 걸러지고, debounce 키도 건드리지 않는다.

### 4.4 천적음 재생 경로

종 → 천적음 매핑은 `data/ontology/birds.v1.yaml` 의 종 항목에 있는 `predator_sound`
필드다 (예: `magpie` → `bird_alert_magpie.mp3`, `/data/sounds/` 의 basename). 대시보드가
`POST /api/ontology/predator-sound` 로 바꾸면 임시 파일에 쓴 뒤 rename 으로 저장한다.
AudioBridge 는 yaml 의 mtime 이 바뀐 때만 다시 읽어 재시작 없이 다음 재생부터 반영한다.

재생 gate 는 소스별 조건과 공통 조건의 직렬 AND 다. 표의 순서가 평가 순서다.

| # | 경로 | 조건 | 통과 기준 | 탈락 시 카운터 |
|---|---|---|---|---|
| A1 | 음향 | echo 제외 | `class_name` 이 `predator_sound` 계열이 아님 | — |
| A2 | 음향 | probe 제외 | `confidence > 0` | — (`mic_status` 만 갱신) |
| A3 | 음향 | 자기 소리 차단 | 마지막 재생 시작 후 `guard_sec` 경과 | `skips_self_sound` |
| A4 | 음향 | 종 특정 | `species` 가 있고 `others` 가 아님 | — |
| A5 | 음향 | 클래스 | `class_name == harmful_call` | — |
| A6 | 음향 | 운영 토글 | `audio.harmful_response_enabled` (기본 true) | `skips_gate` |
| V1 | 영상 | 운영 토글 | `audio.playback_enabled` (기본 true) | `skips_gate` |
| V2 | 영상 | 클래스 | `stable_class` (없으면 `class_name`) 가 `harmful_bird` | — |
| V3 | 영상 | 종 존재 | `species` 가 비어 있지 않음 | `skips_no_mapping` |
| C1 | 공통 | 종 활성 | `species_active.active` 가 0 이 아님 (행이 없으면 활성) | `skips_species_off` |
| C2 | 공통 | 종별 쿨다운 | 그 종의 마지막 재생 후 `audio.playback_cooldown_sec` 경과 (기본 30, 범위 1~300) | `skips_cooldown` |
| C3 | 공통 | 매핑 | ontology 에 그 종의 `predator_sound` 가 있음 | `skips_no_mapping` |
| C4 | 공통 | 재생 슬롯 | 진행 중인 재생이 없고 파일이 존재함 | `play_failures` |

```mermaid
flowchart TD
    S0["SoundEvent 수신"] --> S1{"echo 또는 probe 인가"}
    S1 -->|예| SX["무시"]
    S1 -->|아니오| S4{"자기 소리 차단 창 안인가"}
    S4 -->|예| SK["skip 기록"]
    S4 -->|아니오| S5{"종이 특정된 harmful_call 인가"}
    S5 -->|아니오| SK
    S5 -->|예| S7{"harmful_response_enabled"}
    S7 -->|꺼짐| SK
    S7 -->|켜짐| C1
    D0["DetectionEvent 수신"] --> D1{"playback_enabled"}
    D1 -->|꺼짐| SX
    D1 -->|켜짐| D2{"harmful_bird 인가"}
    D2 -->|아니오| SX
    D2 -->|예| D3{"species 가 있는가"}
    D3 -->|아니오| SK
    D3 -->|예| C1
    C1{"species_active"} -->|비활성| SK
    C1 -->|활성| C2{"종별 쿨다운 경과"}
    C2 -->|아니오| SK
    C2 -->|예| C3{"천적음 매핑 존재"}
    C3 -->|아니오| SK
    C3 -->|예| C4{"재생 슬롯 비어 있음"}
    C4 -->|아니오| SK
    C4 -->|예| P["재생 시작<br/>쿨다운, guard 시각 갱신<br/>predator_sound 발행"]
```

종 s 의 천적음이 시각 t0 에 시작된 뒤의 상태:

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Ready
    Ready --> Guard: 종 s 재생 시작 t0
    Guard --> Cooldown: guard_sec 경과
    Cooldown --> Ready: t0 부터 cooldown_sec 경과
    Cooldown --> Guard: 다른 종 재생 시작
```

| 상태 | 음향 경로 | 영상 경로 |
|---|---|---|
| `Ready` | 통과 | 통과 |
| `Guard` (지금 음원 기준 2.53 s) | 모든 종 차단 | 종 s 만 차단, 다른 종은 통과 |
| `Cooldown` (기본 30 s) | 종 s 만 차단 | 종 s 만 차단 |

보장하는 성질:

- **동시 재생은 1 개다.** 재생 프로세스는 lock 으로 보호한 단일 슬롯에 두고, 수동 재생과
  자동 재생이 같은 슬롯을 쓴다. 슬롯이 차서 실패한 요청은 쿨다운을 갱신하지 않는다.
  재생이 끝난 뒤의 다음 이벤트가 그대로 통과한다.
- **쿨다운은 종 단위이고 두 경로가 공유한다.** 같은 새를 영상과 울음이 동시에 잡아도
  천적음은 한 번 나간다.
- **운영 토글은 최대 2 초 안에 반영된다.** KV 와 `species_active` 조회는 2 초 TTL
  캐시를 거친다. 탐지 이벤트마다 DB 를 열지 않는다.
- **파일명은 basename 만 받는다.** 경로 구분자와 `..` 가 든 이름은 재생 전에 거부한다.

탈락 사유는 최근 판정 로그에 남는다. 전체 50 건과 음향 경로 전용 20 건을 따로 두어 초당
여러 건인 영상 이벤트가 음향 기록을 밀어내지 않는다. `GET /api/control/audio-policy` 가
정책 값, 카운터, 로그, `mic_status` (RMS, peak, top-1 라벨, 마지막 probe 시각)를 돌려준다.

### 4.5 자기 소리 차단

스피커로 나간 천적음은 공기를 거쳐 마이크로 돌아오고, 일반 분류 결과로 도착한다.
A1 은 AudioBridge 가 스스로 발행한 이벤트만 거르므로, 음향 되먹임은 시간 창으로 끊는다.

```python
# apps/api/src/bd_api/self_sound.py (발췌)
MARGIN_SEC = 0.15
FALLBACK_SEC = 2.5        # 천적음 길이를 읽지 못할 때
_CACHE_TTL_SEC = 300.0
def guard_sec() -> float:
    now = time.monotonic()
    if _cache is not None and _cache[0] > now:
        return _cache[1]
    durations = [d for p in SOUNDS_DIR.glob("bird_alert_*") if (d := _duration_sec(p))]
    value = (max(durations) + MARGIN_SEC) if durations else FALLBACK_SEC
    _cache = (now + _CACHE_TTL_SEC, value)
    return value
```

- 창 길이는 **가장 긴 천적음 길이 + 0.15 s** 다. 지금 음원 기준 2.38 + 0.15 = 2.53 s.
  길이는 `ffprobe` 로 읽고 5 분간 캐시한다. 음원을 바꾸면 창이 따라간다.
- 기준 시각은 트리거 경로와 무관한 **마지막 재생 시작 시각**이다. 영상 탐지로 나간
  천적음도 마이크 분류를 막고, 영상 탐지에 의한 방제는 창의 영향을 받지 않는다.
- **반응과 집계가 같은 함수를 쓴다.** AudioBridge 의 gate 와 음향 분류 집계
  (`audio_report`, 통합 시험)가 `guard_sec()` 하나를 공유한다. 집계는 DB 의 재생 시각
  목록에 이진 탐색으로 같은 창을 적용한다.
- 창 길이의 근거는 재생 시각과 분류 시각을 나란히 놓은 측정이다. 길이 1.87 s 의
  천적음에서 재생 소리의 영향을 받은 분류는 재생 시작 후 2.0 s 안에만 있었다.

### 4.6 이벤트와 저장

- bd-audio 의 분류 이벤트(5560)와 AudioBridge 의 재생 알림(5562)은 같은 토픽
  `audio.event` 다. recorder 가 둘 다 구독해 `sound_events` 한 테이블에 적재한다.
  주요 컬럼은 `ts_ns` (recorder 수신 시각, epoch ns), `class_name`, `confidence`,
  `species`, `trigger_source`, `trigger_track_id` 다. `raw_*` 는 저장하지 않는다.
- `predator_sound` 행은 재생 프로세스를 띄운 직후에 발행된다. recorder 는 이 이벤트를
  이벤트 클립의 트리거로도 쓴다 ([`recorder.md`](./recorder.md)).
- probe 행은 `confidence = 0` 으로 저장된다. 분류 집계는 `confidence > 0` 인 행만 센다.

### 4.7 지연

| 구간 | 크기 | 결정 요인 |
|---|---|---|
| 울음 발생 → 청크 완성 | 0 ~ 1 s | 분석 창 1 s, 홉 1 s |
| 청크 → 분류 결과 | 청크당 수십 ms | YAMNet + head, CPU |
| 분류 이벤트 → 재생 시작 | 평균 14 ms, 최대 25 ms (실측) | ZeroMQ 전달, gate 평가, ffmpeg 기동 |

지연의 대부분은 분석 창이다. 분류 이후 구간은 `sound_events` 의 `harmful_call` 행과
그 뒤 600 ms 안에 나온 `predator_sound` 행의 시각 차로 잰다.

## 5. 성능·확인된 동작

| 항목 | 값 | 조건 |
|---|---|---|
| 음향 종 분류 정확도 | 97.8% (정분류 45 / 분류 46) | 통합 시험 10 차시, 유효 분류 한 건 단위 |
| 무음 클립의 분류 | 0 건 (2 차시), 천적음 발동 0 건 | 비유해조류 차시 |
| 천적음 반응 시간 | 평균 14 ms, 최대 25 ms | 울음 분류 → 재생 시작 |
| 2 초 이내 반응 | 8 / 8 차시 | 유해조류 차시 |
| 구간 조회 | 울음 18 회 전부 까치로 분류, 18 회 모두 까치 천적음 재생 | 같은 날 6 분 구간 |
| 천적음이 울리지 않는 구간의 분류 | 39 건 중 38 건이 정답 종 | 자기 소리 차단 창을 정한 측정 |
| head 검증 정확도 | 0.93 | 학습 시 hold-out 15% |

측정 조건: 통합 시험은 조류 영상에 같은 종의 울음을 입힌 클립을 앰프로 재생하고
마이크가 그 소리를 실제 입력으로 받는다. 표본은 음향 분류 46 건, 종은 까마귀·까치·
비둘기다. 차시별 표는 [`results.md`](./results.md) 에 있다.

단위 테스트가 임계값·debounce·probe 판정(`apps/audio/tests/`)과 운영 토글, 쿨다운, 종
비활성, 매핑 없음, echo 무시, 자기 소리 차단(`apps/api/tests/test_audio_bridge.py`)을 고정한다.

## 6. 운영 규칙

| 규칙 | 근거 |
|---|---|
| ALSA 카드는 번호가 아니라 이름으로 지정한다 (`hw:<카드 이름>,0`) | 카드 번호는 열거 순서로 정해진다. 이름은 꽂는 순서와 무관하다 |
| 마이크는 `dsnoop` 으로 열고, 여는 컨테이너는 `ipc: host` 로 띄운다 | 상시 캡처와 마이크 테스트가 같은 장치를 동시에 읽는다 |
| USB 오디오가 연결되면 udev 가 3 초 뒤 bd-audio 와 bd-api 를 재시작한다 | bd-audio 는 기동 시점에 캡처 장치를 열고, 컨테이너의 장치 허용 목록도 기동 시점에 고정된다 |
| 이미지에 `libportaudio2`, `libasound2-plugins`, `alsa-utils` 를 넣는다 | `sounddevice` 가 시스템 PortAudio 로 ALSA 장치를 열고, 볼륨은 `amixer` 로 조절한다 |

## 관련 문서

- [`architecture.md`](./architecture.md) — 프로세스 구성과 토픽
- [`messages.md`](./messages.md) — `SoundEvent` 스키마
- [`models.md`](./models.md) — AI 모델 사양
- [`hardware.md`](./hardware.md) — 오디오 어댑터와 스피커
- [`recorder.md`](./recorder.md) — `sound_events` 적재와 이벤트 클립
- [`evaluation.md`](./evaluation.md) — 음향 분류 집계와 통합 시험 절차
- [`results.md`](./results.md) — 시험 결과
