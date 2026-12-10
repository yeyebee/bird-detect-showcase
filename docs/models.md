# Models — 비전·음향 모델 사양

> 어떤 모델을 어떻게 만들어 어떻게 돌리는가. 두 모델의 입력과 출력, 학습 설정, 추론 경로,
> 확인된 성능을 한 장에 적는다. 인식 파이프라인 전체는 [`perception.md`](./perception.md) 와
> [`audio.md`](./audio.md), 데이터와 재학습은 [`datasets.md`](./datasets.md).

---

## 1. 한눈에

| | 비전 | 음향 |
|---|---|---|
| 모델 | YOLOv11n (Ultralytics) | YAMNet 임베딩 + Dense head |
| 학습 방식 | 사전학습 가중치에서 fine-tune | 임베딩 고정, head 만 학습 |
| 입력 | 1280×720 프레임 → letterbox 1280 | 16 kHz mono 파형, 0.975 초 이상 |
| 출력 | 박스 + 클래스 7 종 + 신뢰도 | 클래스 12 종의 확률 |
| 추론 형식 | ONNX → TensorRT FP32 엔진 | TFLite (YAMNet) + ONNX (head) |
| 실행 장치 | Jetson GPU | Jetson CPU |
| 지연 | p50 67 ms, p95 82 ms | 1 초 단위 분류 |
| 통합 시험 | 정밀도 93.8% (정탐 1,031 / 오탐 68) | 정확도 97.8% (45 / 46) |

통합 시험의 조건과 세는 단위는 [`results.md`](./results.md).

---

## 2. 비전 — YOLOv11n

### 2.1 사양

| 항목 | 값 |
|---|---|
| 구조 | YOLOv11n. 검출 head 는 anchor-free |
| 시작 가중치 | `yolo11n.pt` (사전학습) |
| 클래스 | 7 종: `crow`, `magpie`, `pigeon`, `sparrow`, `bulbul`, `others`, `safe_bird` |
| 방제 대상 | 까마귀, 까치, 비둘기, 참새, 직박구리 |
| 운영 가중치 | r6 |
| 검증 mAP50 | 0.818 (현장 라벨셋의 검증 분할) |
| 추론 입력 | 1280 |
| 엔진 | TensorRT FP32, Jetson 에서 `trtexec` 로 빌드 |

### 2.2 추론 경로

```mermaid
flowchart LR
  F["프레임 1280×720<br/>BGR, 공유 메모리"] --> P["전처리<br/>RGB 변환 · letterbox · /255 · NCHW"]
  P --> E["TensorRT 엔진<br/>FP32, 입력 1280"]
  E --> Q["후처리<br/>클래스 최댓값 · 신뢰도 필터 · NMS"]
  Q --> R["좌표 역변환<br/>letterbox → 원본 픽셀"]
  R --> T["트래커"]
```

| 단계 | 내용 |
|---|---|
| 전처리 | BGR → RGB, 종횡비를 지킨 letterbox (여백 값 114), 0~1 정규화, NCHW 배치 1 |
| 추론 | 고정 입력 크기의 TensorRT 엔진. 프레임은 공유 메모리 슬롯 참조로 받는다 |
| 후처리 | 후보마다 클래스 점수의 최댓값을 신뢰도로, 그 인덱스를 클래스로 삼는다. 신뢰도 하한을 넘는 것만 남기고 class-agnostic greedy NMS (IoU 0.45) 를 적용한다 |
| 좌표 | letterbox 의 배율과 여백으로 원본 프레임 픽셀 좌표로 되돌린다 |
| 인식 단계 | 신뢰도 하한(`perc.min_confidence`)을 넘는 박스만 트랙을 만든다. 하한은 대시보드에서 런타임으로 조정한다 |

### 2.3 설계 결정

| 결정 | 근거 |
|---|---|
| nano 급 모델 | 5 fps 의 프레임 간격 200 ms 안에서 추론, 추적, 제어, 기록이 함께 돈다 |
| FP32 엔진 | 클래스가 5 개 이상인 모델은 FP32 로 만든다. 신뢰도 채널의 정밀도를 보존한다 |
| 엔진을 Jetson 에서 빌드 | TensorRT 엔진은 빌드한 장치와 버전에 묶인다. ONNX 까지만 옮기고 엔진은 현장 장치에서 만든다 |
| 추론 입력 1280 | 학습은 그대로 두고 추론 입력만 올렸다. 1280×720 프레임이 축소되지 않고 들어가 작은 새의 픽셀이 보존된다 |
| 종 다수결 | 프레임 하나의 종 판정이 아니라 트랙의 누적 판정으로 방제 대상을 정한다 |

입력 크기에 따른 지연은 다음과 같다. 같은 가중치, 같은 장치다.

| | 입력 640 | 입력 1280 |
|---|---|---|
| 추론 지연 p50 / p95 | 22 / 35 ms | 67 / 82 ms |
| 28×30 px 의 까치 | 0 건 | 신뢰도 0.52~0.66 으로 탐지 |

![같은 프레임의 640 입력과 1280 입력](./img/input-640-vs-1280.jpg)

*같은 녹화 프레임, 같은 가중치. 위는 전체 프레임, 아래는 흰 테두리 부분을 4 배 확대한 것.*

### 2.4 가중치 회차

| 회차 | 클래스 | 구성 | 검증 mAP50 |
|---|---|---|---|
| r1 | 5 | `bulbul`, `safe_bird` 없는 5 종 | 0.839 |
| r4 | 7 | 현장 라벨셋, 200 epoch | 0.775 |
| r5 | 7 | 현장 라벨셋 + 웹셋 합본, r4 에서 fine-tune | 0.848 |
| r6 | 7 | r5 구성에서 웹셋의 `others` 이미지를 빼고 현장 배경 음성 이미지를 더함 | 0.818 |

r4~r6 의 점수는 같은 현장 검증셋 기준이고, r1 의 점수는 당시 데이터셋의 검증 분할 기준이다.

운영 가중치는 r6 이다. 검증 점수와 배포 판단을 따로 본다. 배포 전에 현장 녹화본을 다시
추론해 배경 오탐을 확인하고, 그 결과가 좋은 쪽을 올린다.

---

## 3. 음향 — YAMNet + Dense head

### 3.1 사양

| 항목 | 값 |
|---|---|
| 임베딩 모델 | YAMNet (TFLite). 가중치는 고정한다 |
| 임베딩 | 프레임마다 1024 차원 |
| head | Dense 256 (ReLU) → Dropout 0.3 → Dense 12 (softmax) |
| 클래스 | 12 종: `crow`, `magpie`, `pigeon`, `sparrow`, `others`, `machinery`, `human_voice`, `wind`, `rain`, `insects`, `vehicle`, `silence` |
| 학습 설정 | Adam, 학습률 1e-3, sparse categorical cross-entropy, 25 epoch, batch 64 |
| head 형식 | ONNX, ONNX Runtime CPU 로 실행 |
| 입력 | 16 kHz mono float32, 최소 15,600 샘플 (0.975 초). 짧으면 0 으로 채운다 |
| 판정 임계 | 신뢰도 0.5 |
| head 검증 정확도 | 0.93 |

### 3.2 추론 경로

```mermaid
flowchart LR
  M["마이크 PCM<br/>16 kHz mono"] --> W["1 초 창"]
  W --> Y["YAMNet<br/>임베딩 T × 1024"]
  Y --> A["시간축 평균<br/>1 × 1024"]
  A --> H["Dense head<br/>12 클래스 확률"]
  H --> C["argmax · 신뢰도<br/>소리 분류로 매핑"]
```

head 의 출력 라벨은 네 가지 소리 분류로 묶인다.

| 소리 분류 | 라벨 | 뒤따르는 동작 |
|---|---|---|
| `harmful_call` | `crow`, `magpie`, `pigeon`, `sparrow` | 종에 맞는 천적음 재생 (gate 통과 시) |
| `mechanical` | `machinery`, `vehicle` | 기록만 |
| `other` | `others`, `human_voice`, `wind`, `rain`, `insects`, `silence` | 기록만 |
| `safe_call` | 비유해조류 라벨을 위한 자리. 지금 head 에는 해당 라벨이 없다 | 기록만 |

### 3.3 설계 결정

| 결정 | 근거 |
|---|---|
| 임베딩 고정 + 작은 head | 학습할 파라미터가 적어 종별 수백 클립 규모의 데이터로 학습한다 |
| 새가 아닌 소리 7 종을 클래스로 | 농기계, 바람, 비, 사람 목소리를 "모름"으로 뭉치지 않고 새 울음과 구분할 대상으로 명시해 배운다 |
| CPU 실행 | GPU 는 비전 추론이 쓴다. 음향은 1 초에 한 번이라 CPU 로 충분하다 |
| 분류와 재생의 분리 | 분류는 음향 프로세스가, 재생 판단은 API 프로세스의 bridge 가 맡는다. 재생 조건(쿨다운, 자기 소리 차단)을 분류기와 따로 바꿀 수 있다 |

울음 분류에서 천적음 재생 시작까지는 평균 14 ms 다.

---

## 4. 모델 교체

두 모델 모두 파일 교체로 바꾼다. 컨테이너 이미지를 다시 만들지 않는다.

| | 비전 | 음향 |
|---|---|---|
| 옮기는 파일 | ONNX | head ONNX + 라벨 파일 |
| 현장에서 하는 일 | Jetson 에서 엔진 빌드 | 없음 |
| 위치 | 호스트 볼륨의 모델 디렉터리 | 호스트 볼륨의 모델 디렉터리 |
| 반영 | 서비스 재시작 | 서비스 재시작 |

절차는 [`operations.md`](./operations.md).

---

## 관련 문서

- [`perception.md`](./perception.md) — 추론 뒤의 추적과 표적 선정
- [`audio.md`](./audio.md) — 음향 파이프라인과 천적음 재생
- [`datasets.md`](./datasets.md) — 클래스 체계, 라벨링, 재학습
- [`results.md`](./results.md) — 통합 시험 결과
- [`hardware.md`](./hardware.md) — 부품 구성
