# Datasets — 데이터와 학습

비전 탐지 모델과 음향 분류 모델의 클래스 체계, 데이터 구성, 라벨링 기준, 학습 설정,
내보내기와 승격 절차를 적는다. 모델의 구조와 추론 경로는 [`models.md`](./models.md),
추론 이후의 추적과 표적 선정은 [`perception.md`](./perception.md) 에 있다.

## 1. 개요

| 항목 | 비전 | 음향 |
|---|---|---|
| 모델 | YOLOv11n | YAMNet 임베딩 (1024) + Dense head |
| 클래스 | 7 (조류 5 종 + `others` + `safe_bird`) | 12 (조류 4 종 + `others` + 비조류 7) |
| 라벨 단위 | bounding box + 클래스 | 시간 구간 + 클래스 (구간당 라벨 1 개) |
| 데이터 원천 | 현장 라벨셋, 공개 웹 이미지셋, 현장 배경 프레임 | 현장 녹음의 라벨 구간 |
| 분할 | task id 의 MD5 hash, val ratio 0.15 | 샘플 index 의 MD5 hash, val ratio 0.15 |
| 학습 | imgsz 640, 운영 가중치 r6 은 r4 에서 fine-tune | 임베딩 고정, head 만 25 epoch |
| 내보내기 | ONNX (opset 16) → TensorRT FP32, 입력 1280 | head 만 ONNX (opset 13) |
| 승격 기준 | `val_map50_95`, 허용 하락 0.02 | `final_val_accuracy`, 허용 하락 0.02 |

## 2. 구성 요소

| 구성 요소 | 선택 | 역할 |
|---|---|---|
| 라벨링 도구 | Label Studio (자체 호스팅) | 비전은 `rectanglelabels`, 음향은 audio region labeling |
| 비전 추출 | `pull_ls_vision.py` | 라벨링 DB(SQLite) → YOLO 데이터셋 (`images/`, `labels/`, `classes.txt`, `data.yaml`) |
| 음향 추출 | `pull_ls_audio.py` | 라벨링 DB → `wav/`, `segments.csv`, `classes.txt` |
| 클래스 재매핑 | `remap_dataset.py` | 외부 YOLO 데이터셋의 클래스 이름 → 운영 클래스 인덱스. 이미지는 hardlink |
| 다중 소스 병합 | `merge_datasets.py` | 소스별 `source_classes.yaml` 과 온톨로지의 `vision_cls_id` 로 병합 |
| 현장 데이터 회수 | `export_field_data.py` | 운영자가 검증한 탐지 클립 → `verified/<species>/`, `false_positive/`, `metadata.csv` |
| 비전 학습 | Ultralytics YOLO (GPU 컨테이너) | `yolo train`, 시작 가중치 `yolo11n.pt` 또는 이전 회차 |
| 음향 학습 | TensorFlow + TF Hub YAMNet, tf2onnx | 임베딩 추출, Dense head 학습, ONNX 변환 |
| 내보내기 | `export_onnx.sh`, `build_trt_engine.sh` (`trtexec`) | ONNX 변환, Jetson 에서 엔진 빌드 |
| 승격 | `promote_gate.py` | 이전 회차와 검증 지표를 비교해 `latest` 링크 갱신 여부를 정한다 |

두 추출 도구는 라벨링 도구의 SQLite 를 직접 읽는다. API token 없이 배치로 돈다.

## 3. 클래스 체계와 온톨로지

### 3.1 비전 7 클래스

클래스 인덱스는 라벨링 도구의 label config 순서다. 추출 도구가 그 순서로 `classes.txt` 와
`data.yaml` 을 쓰고, 학습된 모델의 출력 인덱스가 된다.

| cls | key | 한글 | 도메인 | 라벨링 단축키 |
|---|---|---|---|---|
| 0 | `crow` | 까마귀 | `harmful_bird` | 1 |
| 1 | `magpie` | 까치 | `harmful_bird` | 2 |
| 2 | `pigeon` | 비둘기 | `harmful_bird` | 3 |
| 3 | `sparrow` | 참새 | `harmful_bird` | 4 |
| 4 | `bulbul` | 직박구리 | `harmful_bird` | 5 |
| 5 | `others` | 기타 | `harmful_bird` | 6 |
| 6 | `safe_bird` | 비유해조류 | `safe_bird` | 7 |

- `others` 는 위 5 종이 아닌 유해조류다. 어떤 새인지는 수집 메타데이터의 `species_note` 에
  적는다.
- `safe_bird` 는 방제하지 않는 새를 한 클래스로 묶는다. 종 이름은 `species_note` 에 남긴다.
- 새가 아닌 것(드론, 비닐, 나뭇잎, 그림자, 다른 동물, 사람, 차량)은 클래스를 두지 않는다.
  박스 0 개로 제출한 이미지가 빈 라벨 파일과 함께 hard negative 로 들어간다.

### 3.2 음향 12 클래스

| 구분 | 라벨 | 런타임의 소리 분류 |
|---|---|---|
| 조류 4 종 | `crow`, `magpie`, `pigeon`, `sparrow` | `harmful_call` (종별 천적음 재생 대상) |
| 기타 조류 | `others` | `other` |
| 기계음 | `machinery`, `vehicle` | `mechanical` |
| 환경음 | `human_voice`, `wind`, `rain`, `insects`, `silence` | `other` |

비조류 7 종을 명시적 클래스로 둔다. 농기계, 사람 목소리, 바람을 "모름" 으로 뭉치지 않고
조류 울음과 구분할 대상으로 학습한다. 비조류 라벨은 조류 라벨과 같은 양 이상을 모은다.

### 3.3 온톨로지

`data/ontology/birds.v1.yaml` 은 두 모달리티가 공유하는 종 정의다. 종마다 안정된 `id`,
표시 이름, 도메인, 모달리티별 모델 출력 키, 표시 색, 천적음 파일을 갖는다.

```yaml
# data/ontology/birds.v1.yaml (발췌)
ontology_version: 3
modalities: [vision, audio]
domain_labels: [harmful_bird, safe_bird]
species:
  - id: 0
    key: crow
    kr: 까마귀
    domain: harmful_bird
    vision_cls_id: 0
    audio_class_key: null
    color: "#1f2937"
    display_order: 2
    predator_sound: bird_alert_crow.mp3
```

| 원칙 | 내용 |
|---|---|
| 모델은 종만 낸다 | 도메인(`harmful_bird` / `safe_bird`)은 정책 계층의 값이다. 종별 활성 여부는 DB 의 `species_active` 테이블에서 운영자가 바꾼다 |
| `species.id` 는 바뀌지 않는다 | 새 종은 추가만 한다. 모델을 다시 학습해 출력 인덱스가 바뀌어도 DB 이력의 참조가 유지된다 |
| 모달리티는 `species.id` 로 만난다 | `vision_cls_id` 와 `audio_class_key` 는 독립 학습한 두 모델의 출력 키이고, 같은 `id` 가 late fusion 의 공유 키다 |
| 버전을 올린다 | 종 추가·삭제나 도메인 변경 때 `ontology_version` 을 올린다. DB 레코드가 버전 번호를 함께 저장한다 |

같은 파일의 `non_event` 절은 새가 아닌 것의 예시(음향 7 종, 영상 6 종)를, `fusion` 절은
late fusion 의 정책값(창 1,500 ms, 최소 신뢰도 영상 0.4 / 음향 0.3, 결합 max)을 갖는다.

## 4. 파이프라인

```mermaid
flowchart LR
  LS["Label Studio<br/>SQLite"] --> PULL["pull_ls_vision.py<br/>YOLO 데이터셋, hash 분할"]
  WEB["공개 웹 이미지셋<br/>5 클래스"] --> REMAP["remap_dataset.py<br/>7 클래스 인덱스"]
  REC["현장 연속 녹화"] --> NEG["배경 프레임<br/>박스 0"]
  PULL --> LIST["학습 목록<br/>현장 ×4, 웹, 배경 ×2"]
  REMAP --> LIST
  NEG --> LIST
  PULL --> VAL["검증 분할<br/>고정"]
  LIST --> TRAIN["YOLOv11n 학습<br/>imgsz 640"]
  VAL --> TRAIN
  TRAIN --> EXP["ONNX export<br/>opset 16"]
  EXP --> GATE{"promote gate<br/>mAP50-95"}
  GATE --> ENG["trtexec<br/>FP32 엔진, Jetson"]
  ENG --> CMP["오프라인 비교<br/>같은 녹화 세그먼트"]
  CMP --> DEPLOY["운영 엔진 교체"]
```

음향은 `pull_ls_audio.py` → YAMNet 임베딩 추출 → head 학습 → `head.onnx` → promote gate →
`latest` 링크 순서다.

## 5. 데이터 구성과 규모

### 5.1 비전

규모는 대략적인 값으로 적는다.

| 소스 | 규모 | 내용 |
|---|---|---|
| 현장 라벨셋 | 약 1.4 천 장, 검증 분할 약 200 장 | 현장 촬영과 운영 카메라 캡처. 7 클래스 박스. 박스 0 개 이미지(hard negative) 약 10 ~ 15% |
| 공개 웹 이미지셋 | 약 1.8 만 장 (train 약 1.6 만 장), CC BY 4.0 | 5 클래스. 640×640, 원본당 증강본 3 장 (밝기 ±15%, Gaussian blur 0 ~ 2.5 px, salt-and-pepper 0.1%) |
| 현장 배경 프레임 | 학습 목록에서 2 회 반복 | 연속 녹화에서 비교 대상 두 모델이 모두 아무것도 잡지 않은 프레임. 박스 0, 라벨링 비용 없음 |

웹 이미지셋 train 분할의 박스는 약 2 만 개다. 까마귀와 비둘기가 가장 많고 까치가 가장 적다.

합본 규칙은 세 가지다.

- **반복 가중.** 현장 라벨셋은 웹 이미지셋보다 훨씬 작다. 이미지를 복사하지 않고 학습 목록
  파일에서 현장셋을 4 회 반복해 비중을 맞춘다.
- **클래스 재매핑.** 웹 이미지셋의 5 클래스 이름을 7 클래스 인덱스로 옮긴다. 매핑 값이
  null 인 클래스의 박스는 버린다.
- **검증셋 고정.** 합본 뒤에도 검증은 현장 라벨셋의 검증 분할(약 200 장)로 한다. r4 ~ r6 의
  점수가 같은 기준이 된다.

### 5.2 음향

학습 단위는 파일이 아니라 라벨 구간이다. 추출 결과는 다음 구조다.

```
<out>/
  wav/<task_id>_<name>.wav
  segments.csv     # task_id, wav_relpath, start_sec, end_sec, label, annotator, updated_at, annotation_id
  classes.txt      # label config 순서 = 클래스 인덱스
```

수집 목표는 조류 4 종과 `machinery`, `human_voice` 각 300 구간 이상, `others` 와 `silence`
각 200 이상, `wind`, `rain`, `insects`, `vehicle` 각 150 이상, 합계 약 3,000 구간이다.

## 6. 라벨링 절차와 품질 기준

라벨링은 협력 라벨링 팀이 한다. 1 차 라벨링 → 2 차 검수(경계 사례 재확인, hard negative
후보 표시) → 회차 리뷰(오탐 사례를 재라벨링 대기열에 등록) 순서로 돈다.

| 기준 | 비전 | 음향 |
|---|---|---|
| 원본 규격 | 1920×1080 이상 JPG/PNG | WAV 48 또는 44.1 kHz, mono 권장, 수동 게인, 5 ~ 30 분 연속 녹음 |
| 라벨 단위 | 새 한 마리에 박스 하나. 꼬리와 날개를 포함한 몸 전체 | 울음 한 차례(bout)에 구간 하나. 0.5 ~ 5 초 |
| 겹침 | 겹친 새는 각각 박스 | 종이 겹치면 구간을 나눈다. 구간당 라벨 1 개 |
| 제외 | 60% 이상 가려진 새, 약 8×8 px 미만, 반사상 | 메아리·잔향만 있는 구간 |
| 불확실 | 건너뛴다. 추측으로 라벨을 달지 않는다 | 건너뛴다 |
| 새가 아닌 것 | 박스 0 개로 제출 → hard negative | 비조류 7 클래스 중 하나로 라벨 |
| 다양성 | 시간대, 광량, 거리(5 m 미만 / 10 ~ 20 m / 30 m 이상), 자세, 배경, 개체 수 | 시간대, 거리(같은 세 구간), 배경음 |
| 교차 검증 | 첫 주에 라벨러 두 명이 같은 30 장을 라벨링. 일치율 80% 미만 항목은 주간 리뷰에서 기준을 정한다 | 첫 주에 같은 10 개 파일을 라벨링해 비교한다 |
| 출처 추적 | `metadata.csv` — 파일명, 날짜, 장소, 좌표, 카메라, 거리, 날씨, `species_note` | `metadata.csv` — 파일명, 시작 시각, 장소, 길이, 게인, 바람, 녹음기 |

## 7. 데이터셋 생성

### 7.1 비전 (`pull_ls_vision.py`)

1. label config 의 라벨 순서를 읽어 클래스 인덱스를 정한다.
2. task 마다 첫 annotation 하나를 쓴다. 취소된 annotation 은 건너뛴다
   (`--include-cancelled` 로 포함).
3. 박스의 percent 좌표를 YOLO 정규화 좌표 `cls cx cy w h` 로 바꾸고 0 ~ 1 로 clamp 한다.
   폭이나 높이가 0 이하인 박스는 버린다.
4. 박스가 없는 task 는 이미지와 빈 라벨 파일을 쓴다 (hard negative).
5. 분할은 task id 로 정한다.

```python
# infra/training/pull_ls_vision.py (발췌)
def _split_assignment(task_id: int, val_ratio: float) -> str:
    h = int(hashlib.md5(str(task_id).encode()).hexdigest()[:8], 16)
    return "val" if (h / 0xFFFFFFFF) < val_ratio else "train"
```

- 같은 task 는 다시 추출해도 같은 분할에 들어간다. 라벨이 늘어도 기존 검증 이미지는
  검증에 남는다.
- 파일명은 `<task_id 7 자리>_<원본 이름>` 이다. URL 인코딩된 한글 파일명은 `unquote` 로
  복원한다.
- `--exclude-labels` 는 지정한 라벨의 박스를 빼고 클래스 수를 줄인다. 이미지는 남으므로
  그 영역은 배경으로 학습된다.
- `--dry-run` 은 파일을 쓰지 않고 분할별·클래스별 집계만 낸다.

### 7.2 음향 (`train_yamnet.py` 의 전처리)

1. `segments.csv` 에서 0.3 초 미만 구간을 뺀다.
2. WAV 를 mono 로 읽고 16 kHz 가 아니면 resample 한다.
3. `[start_sec, end_sec]` 로 자른다. 15,600 샘플(0.975 초) 미만이면 뺀다. YAMNet 의 최소
   입력 길이다.
4. YAMNet 이 낸 `(T, 1024)` 임베딩을 시간축으로 평균해 구간당 1024 차원 벡터 하나를 만든다.
5. 샘플이 3 개 미만인 클래스는 뺀다 (`--min-samples-per-class`).
6. 샘플 index 의 MD5 hash 로 train / val 을 나눈다 (val ratio 0.15).

## 8. 학습 설정

### 8.1 비전 — YOLOv11n

| 파라미터 | 기본값 | r4 | r5 · r6 |
|---|---|---|---|
| 시작 가중치 | `yolo11n.pt` | `yolo11n.pt` | r4 의 `best.pt` |
| epochs | 100 | 200 | 60 (best epoch 44 · 45) |
| imgsz | 640 | 640 | 640 |
| batch | 16 | — | — |
| patience (early stopping) | 30 | — | — |
| optimizer | auto | — | — |
| scale 증강 | Ultralytics 기본값 | — | 0.9 |
| val ratio | 0.15 | 0.15 | 검증 분할 고정 |

"—" 는 회차 메타데이터에 기록하지 않는 항목이다. `roll_retrain_vision.sh` 가 한 회차를 한
번에 돌린다.

1. 라벨링 DB 추출 → 데이터셋.
2. YOLOv11n 학습.
3. `best.pt` → ONNX export.
4. `results.csv` 마지막 행에서 mAP50, mAP50-95 를 읽어 `metadata.json` 을 쓴다 (stamp,
   epochs, val ratio, fine-tune 원본, 제외 라벨, 검증 지표).
5. promote gate.
6. 통과하면 `yolo-latest` 링크를 새 stamp 로 옮긴다.

### 8.2 음향 — YAMNet + Dense head

| 항목 | 값 |
|---|---|
| 임베딩 | YAMNet (TF Hub), 가중치 고정, 1024 차원 |
| head | `Input(1024) → Dense(256, ReLU) → Dropout(0.3) → Dense(N, softmax)` |
| optimizer / loss | Adam, learning rate 1e-3 / sparse categorical cross-entropy |
| epochs / batch | 25 / 64 |
| 산출물 | `head.onnx` (tf2onnx, opset 13), `labels.txt`, `metadata.json` |

head 만 ONNX 로 내보낸다. 런타임은 YAMNet 을 TFLite 로 따로 올리고 head 를 ONNX Runtime
CPU 로 돌린다. `metadata.json` 은 sample rate, 임베딩 차원, 클래스 목록, train / val 샘플
수, `final_val_accuracy` 를 싣는다.

## 9. 내보내기와 승격

### 9.1 ONNX → TensorRT 엔진

```
export_onnx.sh best.pt <out_dir> 1280                      # opset 16, simplify, 고정 입력 1280×1280
BD_TRT_PRECISION=fp32 build_trt_engine.sh <model>.onnx     # Jetson, trtexec, workspace 2048 MB
```

| 결정 | 근거 |
|---|---|
| 학습 640, 내보내기 1280 | 1280×720 프레임이 축소 없이 들어간다. 가중치는 그대로이고 추론 입력만 커진다 |
| FP32 | 클래스가 5 개 이상인 모델은 FP32 엔진으로 만든다. 신뢰도 채널의 정밀도를 보존한다 |
| 엔진은 Jetson 에서 빌드 | 엔진은 GPU 아키텍처와 TensorRT 버전에 묶인다. ONNX 까지만 옮긴다. 빌드는 약 6 분이다 |
| 파일 교체로 배포 | ONNX 와 엔진은 호스트 볼륨 `/var/lib/birddetect/models` 에 둔다. `/etc/birddetect.env` 의 `BD_INFERENCE_EXTRA_ARGS` 가 엔진 경로를 가리키고, 컨테이너 이미지는 다시 만들지 않는다 |

### 9.2 promote gate

```
python promote_gate.py --kind vision --new <new>/metadata.json --prev <latest>/metadata.json
```

| 항목 | 값 |
|---|---|
| 비전 지표 | `val_map50_95` (없으면 `map50_95`, `final_val_map50_95`) |
| 음향 지표 | `final_val_accuracy` |
| tolerance | 0.02. `new − prev < −0.02` 이면 exit 1, `latest` 링크를 옮기지 않는다 |
| 이전 값 없음 | 승격한다 (첫 회차, 스키마 변경) |

gate 는 검증 지표를 본다. 운영 엔진의 교체는 한 단계를 더 거친다. 후보 엔진들을 같은 연속
녹화 세그먼트에 오프라인으로 돌려 프레임별 탐지를 비교한 뒤 정한다
([`evaluation.md`](./evaluation.md)).

## 10. 재학습 회차 r1 → r6

| 회차 | 클래스 | 바꾼 것 | 검증 mAP50 / mAP50-95 | 결과 |
|---|---|---|---|---|
| r1 | 5 | 공개 웹 이미지셋으로 학습 (`crow`, `magpie`, `others`, `pigeon`, `sparrow`) | 0.839 / — | 종 단위 탐지의 기준선 |
| r2 | 7 | 현장 라벨셋으로 전환. `bulbul`, `safe_bird` 추가 | — | 직박구리가 탐지 대상에 들어가고, 비유해조류가 방제 대상과 다른 클래스로 나온다 |
| r3 | 6 | r2 데이터에서 `safe_bird` 박스를 제외 (`--exclude-labels`) | — | 6 클래스 구성의 비교 회차. 운영은 7 클래스 구성을 유지한다 |
| r4 | 7 | r2 와 같은 라벨, 200 epoch | 0.775 / 0.549 | v1.0 의 운영 가중치. r5 · r6 의 fine-tune 원본 |
| r5 | 7 | 현장 라벨셋 ×4 + 웹 이미지셋 합본, r4 에서 fine-tune 60 epoch, scale 0.9 | 0.848 / 0.627 | r4 대비 mAP50 +0.072, mAP50-95 +0.078. 까마귀 종 변별 향상. 미배포 후보 |
| r6 | 7 | r5 구성에서 웹 이미지셋의 `others` 포함 이미지 약 3 천 장 제외, 현장 배경 프레임 ×2 추가 | 0.818 / 0.608 | 같은 녹화본에서 배경을 `others` 로 잡는 탐지 0 건. 운영 가중치 |

- r4 ~ r6 의 점수는 같은 현장 검증 분할 기준이다. r1 의 점수는 당시 데이터셋의 검증
  분할 기준이다.
- 클래스 수가 다른 회차는 perception 의 `--label-map` 인자(`species5`, `species6`,
  `species7`)로 받는다. 엔진 경로와 이 인자를 함께 바꾸면 이전 회차로 돌아간다.

## 11. 확인된 결과

| 항목 | 값 | 조건 |
|---|---|---|
| r6 검증 | mAP50 0.818, mAP50-95 0.608 | 현장 검증 분할 |
| 영상 탐지 정밀도 | 93.8% (정탐 1,031 / 오탐 68) | 통합 시험 10 차시, r6, 입력 1280. 종까지 맞아야 정탐 |
| 까치 · 비유해조류 | 421 / 0, 334 / 0 (정탐 / 오탐) | 같은 시험의 까치 4 차시, 비유해조류 2 차시 |
| 음향 종 분류 | 46 건 중 45 건 정분류 | 같은 시험, 12 클래스 head |
| 분할 재현성 | 같은 task 는 재추출해도 같은 분할 | MD5 hash 분할, r4 ~ r6 의 검증 이미지 동일 |

시험의 조건과 세는 단위는 [`results.md`](./results.md) 에 있다.

## 12. 관련 문서

- [`models.md`](./models.md) — 두 모델의 사양과 추론 경로
- [`perception.md`](./perception.md) — 추론, 트래커, 표적 선정, 라벨 매핑
- [`audio.md`](./audio.md) — 음향 파이프라인과 천적음 재생
- [`evaluation.md`](./evaluation.md), [`results.md`](./results.md) — 평가 도구와 통합 시험 결과
- [`operations.md`](./operations.md) — 모델 교체 절차
