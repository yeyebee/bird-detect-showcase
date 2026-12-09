# Audio

마이크로 새 울음을 인식해 종별 천적음을 재생하는 경로다. Vision 만큼이나 회귀가
많았다. 그 회귀를 잡으려고 만든 debug 인프라(raw_rms/peak/label, probe, mic_status
카드)가 현재 시스템의 신뢰도를 지탱한다.

읽는 순서:

1. 흐름 요약: 마이크에서 SoundEvent 와 AudioBridge 를 거쳐 재생까지
2. YAMNet base + custom head 조합의 이유
3. 학습 라벨(12 클래스)과 SoundClass 매핑
4. 회귀 경과 (SoundDecision.species 누락, "others" 흡수, threshold 0.7 실패, 실제 crow 를
   silence 로 분류, USB 접촉 불량)
5. Debug 인프라 (probe, raw_*, mic_status)
6. AudioBridge 라우팅 로직 (KV gate, species_active, cooldown, ontology lookup)

---

## 1. 흐름

```mermaid
flowchart TD
  MIC["USB mic (/dev/snd)"]
  SRC["bd-audio<br/>SoundDeviceSource.iter_frames() → np.float32 chunk<br/>16 kHz mono, chunk_samples = 16000 = 1 s"]
  CLS["YAMNetOnnxClassifier.classify(chunk)<br/>tflite YAMNet base → embedding (1024)<br/>onnxruntime head → probs (12)"]
  PIPE["AudioPipeline._handle_chunk<br/>threshold + debounce + probe (5 s)"]
  EVT["audio.event (ZMQ)"]
  BRG["bd-api AudioBridge (별도 thread)<br/>gate: playback_enabled + harmful_response_enabled (KV)<br/>gate: species_active (SQLite species_active 테이블)<br/>cooldown: 종별 30 s in-memory dict<br/>ontology lookup: species → predator_sound.wav"]
  PLAY["audio_out.play_sound(wav) + SoundEvent(predator_sound) PUB"]
  REC["bd-recorder<br/>SQLite sound_events + 자동 클립 트리거"]

  MIC -->|"PortAudio InputStream (callback → queue)"| SRC
  SRC --> CLS
  CLS -->|"SoundDecision(class_name, confidence, species, raw_label/rms/peak)"| PIPE
  PIPE -->|"SoundEvent PUB (5560)"| EVT
  EVT --> BRG
  BRG --> PLAY
  PLAY --> REC
```

---

## 2. YAMNet base + custom head

### 왜 YAMNet 을 그대로 안 쓰는가

Google YAMNet 은 521 개 AudioSet 라벨을 낸다. 그중에 "crow / rooster / chicken" 같은 새
라벨은 있지만, 그대로 쓰기에는 모자란 점이 있다.

- 대상 종(crow / magpie / pigeon / sparrow / bulbul)으로 세밀하게 매핑되지 않는다.
- 국내 현장 배경음(트랙터, 시장 소음, 한국어 잡담)에 맞춰 조정되어 있지 않다.
- 참새와 직박구리 같은 가까운 종을 구분하지 못한다.

### 왜 완전 재학습이 아닌가

Jetson 위에서 안정적으로 돌리려면 큰 모델은 부담이다. 그렇다고 CNN 을 처음부터
학습하기에는 데이터가 부족하다. 절충안은 다음과 같다.

- YAMNet base 는 freeze 한다. MobileNet 기반 embedding extractor 다 (tflite).
- head 만 학습한다. 구조는 1024 → 256 (ReLU) → dropout 0.3 → 12-class softmax 다.
- head 는 ONNX 로 둔다. 수백 KB 라 CPU 로도 무리가 없다.

### 백엔드 선택

- YAMNet base: tflite-runtime (CPU)
- head: onnxruntime (CPU)

두 라이브러리가 한 프로세스에 함께 들어간다. 대신 `numpy<2` pin 이 필요하다.
tflite-runtime 이 요구하기 때문이다.

이 pin 은 다른 컨테이너와 충돌한다. ultralytics 최신 버전은 numpy>=2 이기 때문이다.
**bd-audio 만 격리 컨테이너**로 두는 근거가 여기에 있다.

### GPU 안 씀

Jetson GPU 는 vision 추론이 이미 차지하고 있다. YAMNet embedding 과 Dense head 정도는
CPU 로도 실시간에 여유가 있다. 1 s chunk 하나에 수십 ms 가 든다.

### 유닛 구조

`apps/audio/src/bd_audio/classifier.py:YAMNetOnnxClassifier`:

```python
def classify(self, samples) -> SoundDecision:
    pcm = mono float32
    # min 0.975 s = 15600 sample @ 16 kHz. 짧으면 zero-pad
    if pcm.shape[0] < 15600: pad
    yamnet.invoke(pcm) → emb (T, 1024)
    emb_pooled = emb.mean(axis=0, keepdims=True)  # (1, 1024)
    probs = head.run(emb_pooled)                 # (12,)
    top_idx = argmax; conf = probs[top_idx]
    lbl = labels[top_idx]                        # 학습 라벨
    rms = sqrt(mean(pcm²)); peak = max(|pcm|)
    sound_class, species = _label_to_class(lbl)  # 12 → 4 SoundClass 매핑
    return SoundDecision(sound_class, conf, species, raw_label=lbl, raw_rms=rms, raw_peak=peak)
```

`raw_label`/`raw_rms`/`raw_peak` 는 head 원본 top-1 과 마이크 입력 레벨을 진단하는 데
쓴다. 뒤에서 설명할 회귀들 때문에 SoundDecision 스키마에 자리 잡았다.

---

## 3. 학습 라벨 vs SoundClass

`_label_to_class()` 매핑은 향후 라벨 확장(bulbul / safe_bird 서브카테고리 등)을 예약해
코드에 미리 정의해 두었다. **실제 배포된 labels.txt 는 아래 12 개**다 (7-13자 학습본).

`crow / magpie / pigeon / sparrow / others / machinery / human_voice / wind / rain / insects / vehicle / silence`

재학습으로 라벨셋을 확장해도 코드를 바꿀 필요가 없다. `labels.txt` 만 교체하면
반영된다.

### 매핑 규칙 (코드 상 정의 — idealized ontology)

| 라벨 (예약 포함) | SoundClass 매핑 | 방제 발동 |
|---|---|---|
| crow, magpie, pigeon, sparrow, bulbul (예약) | `harmful_call` (species 채움) | ✓ 종별 천적음 |
| safe_bird, heron, swallow, great_tit, turtle_dove (예약) | `safe_call` | ✗ |
| machinery, vehicle, drone (예약) | `mechanical` | ✗ |
| others, human_voice, wind, rain, insects, silence | `other` | ✗ |

**bulbul / safe_bird / heron / swallow / great_tit / turtle_dove / drone 은 현재
labels.txt 에 없다.** 이후의 재학습에 대비해 예약해 둔 것이다. 배포본에서는 실제로
학습된 라벨만 head 가 분류한다.

`SoundClass` 는 pipeline 이 발행하는 `SoundEvent.class_name` 과 일치한다
(`packages/messages/src/bd_messages/events.py` 참조).

```
harmful_call / safe_call / mechanical / other / predator_sound / predator_call
```

`predator_sound` / `predator_call` 은 AudioBridge 가 능동 재생할 때 PUB 하는 echo
이벤트다. recorder 가 이것을 받아 클립을 자동 저장하고 KOLAS 통계에 반영한다.

---

## 4. 회귀 서사

### 회귀 A: `SoundDecision.species` 가 SoundEvent 로 전달 안 됨 (dead code)

**증상**: bd-audio 가 crow 를 인식하는데도 종별 천적음(crow 전용 wav)이 나오지 않는다.
Bridge 로그에는 항상 `no_species` skip 이 남는다.

**원인**: `AudioPipeline._handle_chunk` 가 `SoundDecision.species` 를 `SoundEvent.species`
에 담지 않고 있었다. 오래된 dead code 다. 초기 mock 시절에는 pipeline 이 자체 species 를
쓰지 않았고, 실제 YAMNet 을 배포한 뒤에도 이 줄이 옮겨 가지 않았다.

**조치** (커밋 `0ea1fd1`):

```python
ev = SoundEvent(..., species=decision.species, raw_label=..., raw_rms=..., raw_peak=...)
```

교훈: 같은 인터페이스의 구현이 mock 에서 실제로 넘어갈 때는 필드 전달이 빠짐없는지
스키마 수준의 테스트로 확인해야 한다.

### 회귀 B: "others" 가 harmful 을 흡수

**증상**: YAMNet head 가 사람 말소리, 기계음, 알 수 없는 소리를 신뢰도 99% 로 "others" 로
분류한다. `_HARMFUL_SPECIES` 초기 리스트에 "others" 가 들어 있어 pipeline 이 이것을
`harmful_call` 로 발행한다. Debounce key 가 "harmful_call" 이라 **직후에 온 진짜 crow
이벤트가 debounce 로 억제된다.**

**원인**: head 를 학습할 때 "다른 소리 fallback" 용으로 만든 "others" 라벨이 저확신
버킷이 아니라 사실상 고확신 흡수 버킷이 됐다. 클래스 불균형 문제다. others 샘플이
다양하고 많다.

**조치**: `_HARMFUL_SPECIES` 에서 "others" 를 뺐다. `_label_to_class("others")` 는
`"other"` 로 매핑된다. SoundClass 가 "other" 가 되므로 AudioBridge 의 재생 gate 를
통과하지 못한다. Debounce key 도 "other" 로 분리된다.

Vision 쪽 `others` 는 그대로 인정한다. 그쪽은 시각적으로 "잘 모르지만 새" 라는 뜻이라
방제 대상이다. Audio 의 "others" 만 발동에서 제외한다.

### 회귀 C: threshold 0.5 → 0.7 상향 실패

**증상**: 시연장에서 참새 인식 신뢰도가 57% 로 아슬아슬했다. 슬라이더로 threshold 를
0.7 로 올려 저확률 오탐을 억제하려 했다.

**결과**: crow 와 magpie 조차 실제 현장에서는 신뢰도가 60–75% 대라 threshold 를 넘지
못했다. 재생이 전혀 되지 않았다.

**원복**: 0.7 → 0.5 (커밋 `0acc57e`). 제대로 된 해결은 데이터를 보강한 뒤의 재학습이다.
`AudioConfig` 에 CLI threshold 는 그대로 두되 기본값은 0.5 로 고정했다.

### 회귀 D: 시연장 스피커 재생음 인식 실패

**증상**: 학습 val_acc 는 0.93 인데, 시연장에서 스피커로 crow wav 를 재생하면 `silence`
나 `wind` 로 분류한다. UI 대시보드에는 "인식 없음" 이 뜬다.

**원인 (추정)**:

- 시연장 마이크가 스피커에서 멀었다 (거리 감쇠).
- 학습 데이터는 필드 녹음(직접음 + 자연 잔향)이다. 스피커 재생은 재생 왜곡 + 방 잔향이라
  embedding 분포가 벗어났다.
- 마이크 gain 이 낮아 chunk RMS 가 무음 수준이었다.

이 시점까지 UI 에는 "왜 인식 안 되는지" 를 알려 주는 진단 정보가 전혀 없었다.
**debug 인프라가 없어서 문제의 크기를 잴 수 없었다.**

### 회귀 E: USB 마이크 접촉 불량

**증상**: 특정 시간대 이후 이벤트 발행이 뚝 끊긴다. `bd-audio` 로그의
`chunks_processed` 는 꾸준히 늘어난다.

**원인**: USB 마이크 커넥터가 마모돼 있었다. 오디오는 흘러오지만 실제 진폭이 노이즈
floor 아래였다. 분류는 계속됐지만 결과가 항상 `silence` 였고, threshold 미달이라 발행이
없었다. 그래서 UI 는 "정상 조용" 으로 표시했다.

**조치**: 하드웨어 쪽이다 (커넥터 교체). 재발 방지 인프라로는 아래의 debug 시스템을
붙였다.

### v1.1 회귀 F: 카드 번호가 밀려 다른 장치를 열었다 (2026-10)

**증상**: 마이크도 무음, 스피커도 무음. 장치도 컨테이너도 정상으로 보인다.

**원인**: ALSA 설정이 카드를 **번호**(`hw:0,0`)로 가리켰다. 카드 번호는 열거 순서로
정해진다. USB 오디오를 부팅 뒤에 꽂았더니 내장 오디오 장치들이 앞 번호를 차지하고
USB 오디오는 뒤 번호가 됐다. 0 번은 HDMI 였다.

**조치**: 카드를 **이름**으로 지정했다 (`hw:<카드이름>,0`). 이름은 열거 순서와 무관하다.
§7 의 "ALSA default 를 `hw:0,0` 으로 고정한다" 는 이 시점부터 이름 지정으로 읽는다.

### v1.1 회귀 G: 다시 꽂았는데 복구되지 않는다 (2026-10~11)

**증상**: USB 오디오를 뺐다 꽂으면 분류가 멈추고, 대시보드의 마이크 테스트와 천적음
재생도 실패한다.

원인이 셋이었고 하나씩 드러났다.

1. **스트림은 스스로 다시 열리지 않는다.** bd-audio 의 PortAudio 스트림은 장치가
   사라지면 끝난다. udev 규칙으로 USB 오디오의 add 이벤트에 bd-audio 를 재시작했다.
2. **컨테이너의 장치 허용 목록은 기동 시점에 고정된다.** 재생을 맡는 bd-api 는
   재시작 대상이 아니었다. 뒤에 꽂힌 카드의 장치 노드는 보이지만 열 수 없었다.
   udev 가 bd-api 도 재시작하게 했다.
3. **너무 빨리 재시작하면 빈 스트림이 열린다.** 카드 노드가 생긴 직후에는 장치가
   아직 준비되지 않았다. 오류 없이 열리고 데이터만 오지 않는다. 재시작을 3 초
   늦췄다. 실측으로 정한 값이다.

회귀 E 와 같은 종류다. **"조용하다" 와 "고장났다" 가 구분되지 않는 상태**가 가장
오래 간다. 3 번은 §5 의 5 초 주기 probe 이벤트가 끊긴 것으로 판별했다. 정상이면
소리가 없어도 probe 는 온다.

### v1.1 회귀 H: 자기가 낸 소리에 다시 반응한다 (2026-11)

**증상**: 천적음이 스피커로 나가는 동안 마이크가 그 소리를 조류 울음으로 분류한다.
울음 반응이 켜져 있으면 다시 천적음이 나간다.

§6 의 audio gate 첫 줄(`predator_sound` echo 제외)은 **bd-api 가 스스로 발행한
이벤트**만 거른다. 스피커에서 나와 공기를 거쳐 마이크로 들어온 소리는 일반 분류
결과로 도착하므로 그 gate 를 지난다.

**실측 (2026-11-18)**: 분류 시각을 천적음 재생 시각과 나란히 놓았다.

| 시점 | 분류 결과 |
|---|---|
| 천적음이 울리지 않을 때 | 39 건 중 까치 38, 비둘기 1 |
| 까치 천적음 시작 후 2.0 초 안 | 21 건 중 참새 15, 비둘기 4, 까치 2 |
| 울음 음원 없이 천적음만 87 회 | 4 회가 참새로 분류 |

오분류는 재생 시작 후 2.0 초 안에만 있었고(천적음 길이 1.87 초), 정상 분류는 2.5 초부터
다시 나왔다. 참새로 들은 분류가 참새 천적음을 다시 울리는 연쇄도 있었다.

**조치**: 천적음 재생 시작부터 (가장 긴 천적음 길이 + 여유 0.15 초) 동안 도착한 마이크
분류는 반응하지 않고 집계에도 넣지 않는다. 지금 음원 기준 2.53 초다. 제외한 건수는
별도 카운터로 남긴다.

```python
# apps/api/src/bd_api/self_sound.py (발췌)
MARGIN_SEC = 0.15
FALLBACK_SEC = 2.5      # 천적음 길이를 못 읽을 때

def guard_sec() -> float:
    """천적음 재생 시작 뒤 마이크 분류를 무시하는 시간(초). 천적음 파일이 바뀌면 5분 안에 따라간다."""
    global _cache
    now = time.monotonic()
    if _cache is not None and _cache[0] > now:
        return _cache[1]
    durations = (
        [d for p in SOUNDS_DIR.glob("bird_alert_*") if (d := _duration_sec(p))]
        if SOUNDS_DIR.is_dir() else []
    )
    value = (max(durations) + MARGIN_SEC) if durations else FALLBACK_SEC
    _cache = (now + _CACHE_TTL_SEC, value)
    return value
```

반응(AudioBridge)과 집계(통합 시험 표)가 이 함수 하나를 같이 쓴다. 값이 둘이면
"분류는 기록됐는데 반응은 없었다" 는 어긋남이 생긴다. 차단하는 동안에도 영상 탐지에
의한 방제는 그대로 나간다.

시간 창이라는 거친 방법이다. 재생 중에 실제 새가 울어도 놓친다. 그 손실보다 되먹임
고리를 끊는 쪽이 중요했고, 창이 수 초로 짧다.

---

## 5. Debug 인프라

회귀 D 와 E 를 겪은 뒤에 만든 3-layer debug pipeline 이다.

### Layer 1: `SoundDecision` 에 raw_* 필드 추가

```python
@dataclass(frozen=True, slots=True)
class SoundDecision:
    class_name: SoundClass
    confidence: float
    species: str | None
    raw_label: str | None    # head top-1 원본 라벨 ('silence', 'wind', 'crow', ...)
    raw_rms: float | None    # chunk RMS (0.005 이하 = 무음, 0.05+ = 정상)
    raw_peak: float | None   # peak amplitude (clip 여부)
```

### Layer 2: Pipeline `probe_interval_sec` (5 s)

Threshold 에 못 미친 chunk 는 원래 발행하지 않고 건너뛰었다. 그래서 UI 는 "마이크가
살아있는지" 조차 알 수 없었다.

**조치**:

```python
if below_threshold:
    if (now_ns - self._last_probe_ns) >= probe_interval_ns:
        # 5 초에 1 번, threshold 미달이어도 SoundEvent 발행
        # 단 confidence=0.0 마킹 → bridge 재생 gate 통과 방지
        is_probe = True
    else:
        suppressed += 1
        return
```

이렇게 하면 조용한 상태에서도 **5 초마다 raw_rms/peak/label 을 실은 이벤트**가
발행된다. UI 는 마이크 상태를 항상 볼 수 있다.

Probe 는 pipeline 이 `confidence=0.0` 으로 명시해 표시한다. AudioBridge 는 이 값을 보고
재생 gate 를 통과시키지 않는다 (`if ev.confidence <= 0.0: return`).

### Layer 3: AudioBridge `mic_status` stats

```python
if ev.raw_rms is not None:
    self._stats.mic_rms = ev.raw_rms
if ev.raw_peak is not None:
    self._stats.mic_peak = ev.raw_peak
if ev.raw_label is not None:
    self._stats.mic_top1_label = ev.raw_label
    if ev.confidence > 0.0:
        self._stats.mic_top1_conf = float(ev.confidence)
```

`AudioBridge.stats()` 는 이 값을
`mic_status: {rms, peak, top1_label, top1_conf, last_probe_ts_ns}` 로 내보낸다. API
`/api/audio/bridge/stats` 가 이것을 프론트로 전달한다.

### UI 마이크 debug 카드

- RMS 게이지: 0.005 이하(무음) / 0.005–0.05(약함) / 0.05+(정상)를 색으로 구분한다.
- Top-1 라벨: 지금 마이크 소리가 무엇으로 들리는지 보여 준다 (silence / wind / crow / ...).
- Last probe 시각: 5 s probe 가 오지 않으면 마이크가 죽은 것이다.

시연 중의 회귀 진단이 몇 배 빨라졌다. "왜 안 잡혀요?" 라는 질문이 오면 카드를 한 번
보고 원인이 무음인지, 오분류인지, 프로세스가 죽은 것인지 바로 가린다.

### 부수 효과: recent_audio 분리

Detection 이벤트가 초당 10+ 건 나오면 최근 이벤트 로그(deque maxlen 50)를 도배해서
audio 이벤트가 밀려난다.

**조치** (`2ffda82`): `recent` 와 별개로 `recent_audio` deque 를 두어 audio 만 따로 볼
수 있게 했다. UI 는 두 로그를 나눠 표시한다.

---

## 6. AudioBridge 라우팅

코드는 `apps/api/src/bd_api/audio_bridge.py` 에 있다. 400+ 줄이 된 것은 실제 현장에서
필요했던 gate 조합이 계속 추가된 결과다.

### 소스 2 종 · 액션 1 종

- SUB `perception.detection` (5557) — vision 에서 온 새 감지
- SUB `audio.event` (5560) — 마이크에서 온 소리 감지

두 소스 모두 `_try_play(species, source=...)` 로 모인다.

### Gate 순서 (detection 소스)

```
DetectionEvent 도착
  ↓
KV audio.playback_enabled 확인 (default true) — false 면 카운터만, recent 안 남김
  ↓
stable_class == "harmful_bird" 확인 — safe_bird 는 재생 안 함 (통계만)
  ↓
ev.species 존재 확인 — 없으면 skip (1-class 모델)
  ↓
_try_play(species, source="detection", ...)
```

### Gate 순서 (audio 소스)

```
SoundEvent 도착
  ↓
class_name in (predator_sound, predator_call) 이면 echo 이므로 return (재발동 회귀 방지)
  ↓
last_audio_event_ts_ns 업데이트 + audio_events_seen++
  ↓
raw_rms/peak/label 있으면 mic_status 갱신
  ↓
ev.confidence <= 0.0 이면 probe → return (재생 gate 통과 방지 + recent_audio flood 방지)
  ↓
ev.species in (None, "", "others") 이면 recent_audio 기록 + return
  (audio 는 "others" fallback 이 오탐 성격이라 발동 안 함. vision 은 인정)
  ↓
ev.class_name != "harmful_call" 이면 recent_audio 기록 + return
  (silence/wind/other/mechanical 은 표시만 하고 발동 안 함)
  ↓
KV audio.harmful_response_enabled 확인 (default true)
  ↓
_try_play(species, source="audio", ...)
```

### `_try_play` 공통 로직

```
species_active gate (SQLite species_active 테이블, TTL 2 s 캐시)
  ↓ active=False 면 skips_species_off++
cooldown 체크 (in-memory dict, default 30 s)
  ↓ cooldown 안이면 skips_cooldown++ (남은 초 recent 에 기록)
predator_sound lookup (ontology species_meta[species].predator_sound)
  ↓ None 이면 skips_no_mapping++
audio_out.play_sound(wav)
  ↓ AudioBusyError 면 재시도 없이 skip
성공: cooldown 갱신 + plays_dispatched++ + SoundEvent(predator_sound) PUB
```

### 왜 KV 를 TTL 캐싱

Detection 이벤트는 초당 여러 건 온다. 그때마다 `sqlite3.connect` 로 KV 와
species_active 를 조회하는 것은 과하다. 그래서 2 초 TTL 캐시(`_kv_cache`,
`_species_active_cache`)로 완화했다.

UI 토글은 최대 2 초 뒤에 반영된다. 무인 운영에서 튜닝하는 경우라면 허용 범위다.

### 왜 recent 를 detection/audio 분리

- `recent` — 모든 판정 (detection + audio) 최근 50 개
- `recent_audio` — audio 소스만 최근 20 개
- `recent_plays` — action="play" 만 최근 5 개 (요약 카드용)

시연장 상황을 카드 한 장으로 요약할 때 3 종을 모두 표시한다. 진단용(`recent`)과
요약용(`recent_plays`)이 같은 buffer 를 쓰면 이벤트가 몰릴 때 서로 방해한다.

### `predator_sound` 매핑

`data/ontology/birds.v1.yaml` 의 각 species 항목:

```yaml
- key: crow
  predator_sound: bird_alert_crow.mp3
```

Ontology 파일은 UI 의 드롭다운으로 편집할 수 있고, 매핑은 즉시 저장된다. AudioBridge 는
`ontology_getter()` 를 부를 때마다 최신 내용을 읽는다 (hot-reload).

Wav 파일 자체는 `/data/sounds/` 안의 basename 으로 참조한다. 경로 traversal 은
`play_sound` 가 파일명을 검증해 막는다.

---

## 7. 알려진 함정

- ALSA default 를 `hw:0,0` 으로 고정한다. 하지 않으면 PortAudio 가
  `max_input_channels=0` 인 default 로 라우팅해 초기화에 실패한다. bd-audio 와 bd-api
  컨테이너 모두 `asound.conf` 를 bind mount 한다.
- `ipc: host` 가 필요하다. dsnoop 이 System V shm 을 쓰기 때문이다. IPC namespace 를
  격리하면 bd-audio 가 shm 을 만든 뒤 bd-api 가 접근하지 못한다.
- `libasound2-plugins` 가 없으면 PortAudio 가 hw device profile 파싱에 실패한다. 그래서
  이미지에 명시해 넣었다.
- 동시 mic capture 는 dsnoop 으로만 한다. `/dev/snd` 전체 mount 는 두 컨테이너가 다
  하지만, 실제 mic 접근은 dsnoop 라우팅이 있어야 겹치지 않는다.
- v1.1: 카드는 번호가 아니라 이름으로 지정한다 (회귀 F).
- v1.1: hot-plug 뒤에는 컨테이너를 재시작해야 한다. 장치 허용 목록이 기동 시점에
  고정되기 때문이다. 재시작은 카드 노드가 생기고 몇 초 뒤에 한다 (회귀 G).
- v1.1: 스피커와 마이크가 같은 공간에 있으면 되먹임이 생긴다. 재생 중의 분류는
  제외한다 (회귀 H).

---

## 참고

- `apps/audio/src/bd_audio/classifier.py` — YAMNet + head + SoundDecision
- `apps/audio/src/bd_audio/pipeline.py` — threshold + debounce + probe 로직
- `apps/audio/src/bd_audio/source.py` — SoundDeviceSource (PortAudio callback → queue)
- `apps/api/src/bd_api/audio_bridge.py` — SUB → gate → play + PUB (라우팅 전체)
- `packages/messages/src/bd_messages/events.py` — `SoundEvent` 스키마 (raw_* 필드 정의)
- `data/ontology/birds.v1.yaml` — species → predator_sound 매핑
