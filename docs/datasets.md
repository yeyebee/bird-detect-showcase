# 데이터셋 (Vision / Audio)

Vision(조류 종 감지)과 Audio(조류 소리 인식) 두 모달리티를 협력 라벨링 팀과 함께
반복해서 라벨링해 왔다. 두 프로젝트 모두 원본은 자체 호스팅 Label Studio
(`<label-studio-host>`)에 있다. 학습 파이프라인은 LS SQLite 를 직접 읽어 YOLO / YAMNet
학습 데이터로 변환한다. 라벨링 API token 이 필요 없어 배치가 단순하다.

원 저장소 대응:

- `infra/training/pull_ls_vision.py` — LS Project 6 에서 YOLO 데이터셋 생성
- `infra/training/pull_ls_audio.py` — LS Project 5 에서 wav 와 segments.csv 생성
- `infra/training/roll_retrain_vision.sh` — 재학습을 한 번에 실행 (pull, train, export, gate 순)
- `infra/training/train_yamnet.sh` — YAMNet head fine-tune 을 한 번에 실행
- `infra/training/promote_gate.py` — 새 모델과 이전 모델의 metric 을 비교하는 승격 gate
- `data/ontology/birds.v1.yaml` — 종 ontology (single source of truth)

---

## Vision (LS Project 6)

### 클래스 (7-class 실 배포)

| ID | key | 한글 | 도메인 | 비고 |
|---|---|---|---|---|
| 0 | crow | 까마귀 | harmful | |
| 1 | magpie | 까치 | harmful | |
| 2 | pigeon | 비둘기 | harmful | |
| 3 | sparrow | 참새 | harmful | |
| 4 | bulbul | 직박구리 | harmful | |
| 5 | others | 기타 | harmful | 위 5종 외 감지 대상 |
| 6 | safe_bird | 보호종 | safe | 백로/제비/박새 등 (서브카테고리 미분화) |

라벨링 정책은 `rectanglelabels` (박스 + 클래스)다. 박스 0 개로 제출한 이미지는 hard
negative 로 본다. LS 에서 "새 아님" 이미지를 그대로 완료 처리하면, 학습할 때 그
이미지가 빈 라벨 파일과 함께 복사되어 배경 학습에 쓰인다.

### safe_bird 서브카테고리 문제

`safe_bird` 는 원래 "보호 대상 새 전부" 를 한 클래스로 묶었다. 학습 데이터에서 백로 /
제비 / 박새 같은 이질적인 새들이 한 라벨로 몰리자 v2 학습에서 심각한 오탐이 나왔다.
**까마귀가 safe_bird 로 분류되어 방제를 건너뛰었다.** 이것이 시연 회귀로 이어졌다.

원인은 safe_bird 클래스가 너무 넓다는 데 있다. 모델은 "이 새는 crow 도 아니고 magpie 도
아니면 일단 safe_bird" 라는 식으로 낮은 확신도로 분류한다. crow 의 검은 실루엣이
safe_bird 의 일부 어두운 배경이나 새와 혼동된다.

임시 조치 (2026-07-13, v3):

```bash
python infra/training/pull_ls_vision.py \
  --ls-db <LS_SQLITE> --ls-media-root <LS_MEDIA> \
  --project-id 6 --val-ratio 0.15 --out <OUT> \
  --exclude-labels safe_bird
```

`--exclude-labels safe_bird` 는 safe_bird 라벨의 박스를 버린다. classes.txt 에서도
빠진다 (nc 감소). 그러나 그 자리의 이미지는 그대로 복사되고 라벨 파일이 비어 hard
negative 로 학습된다. 그 결과 그 자리의 crow 오탐 신뢰도가 낮아진다.

v3 은 감지 성능이 낮아 롤백했고, 실제 배포는 v4 (7-class)로 되돌아갔다. 근본 해결은
safe_bird 를 서브카테고리로 다시 라벨링한 뒤 재학습하는 것이다 (백로/제비/박새 등 종별
세분화). 이 작업이 다음 라벨링 사이클의 최우선 과제다.

### 데이터 규모

대략적인 규모만 적는다. 정확한 수치는 공개하지 않는다.

- 원본 이미지: 수 천 장 (야외 실제 촬영 + 시연 카메라 캡처)
- 학습/검증: `--val-ratio 0.15` (해시 기반 결정론적 분할)
- hard negative: 전체의 약 10 ~ 15 % (박스 0)
- 클래스 불균형: crow / magpie / pigeon 이 많고 bulbul / others 가 적음

### 학습 파이프라인 (roll_retrain_vision.sh)

재학습을 한 번에 돌리는 흐름은 다음과 같다.

```
1) LS project 6 export → images/labels + data.yaml (val ratio 분할)
2) (옵션) 기존 baseline 과 merge — 데이터 확장 (fine-tune 이 더 안전, 현재 skip)
3) YOLOv11n 학습 (~/models/yolo-<STAMP>/train/)
4) best.pt → best.onnx export (Jetson TRT 빌드 준비)
5) 결과 정리: models/yolo-<STAMP>/{best.pt, best.onnx, metadata.json}
6) promote_gate.py — 이전 latest 대비 val_map50_95 검증 (tolerance 0.02)
7) 통과 시 models/yolo-latest → 새 stamp symlink
```

원 저장소에서는 아래처럼 쓴다. 외부 GPU 노드 `<gpu-node>` 에서 실행한다.

```bash
bash infra/training/roll_retrain_vision.sh \
  --in-datasets ~/datasets \
  --out-models  ~/models \
  --val-ratio 0.15 \
  --epochs 100 \
  --fine-tune-from ~/models/yolo-latest/train/exp/weights/best.pt
```

### 배포 (수동)

```bash
scp ~/models/yolo-latest/best.onnx <edge-lan>:/tmp/
ssh <edge-lan> 'sudo mv /tmp/best.onnx /var/lib/birddetect/models/vision-r1.onnx && \
                sudo ~/bird-detect/infra/scripts/build_trt_engine.sh \
                     /var/lib/birddetect/models/vision-r1.onnx'
ssh <edge-lan> 'sudo systemctl restart birddetect'
```

5+ class TRT engine 은 **FP32 가 필수**다. FP16 에서는 sigmoid 채널이 dynamic range
밖에서 saturate 하는 회귀가 있었다. 신뢰도 0.012 대 정상 0.94 로 기록해 둔 이력이 있다.

### v1.1 — 합본 학습과 배경 음성 (2026-11)

위 파이프라인의 2) 단계 "기존 baseline 과 merge" 는 v1.0 에서 skip 이었다. 그 결과
초기 5 종 모델이 쓰던 공개 웹 이미지셋이 7 종 학습에는 한 번도 들어가지 않았다.
스캐폴드만 있고 실행되지 않는 단계는 "하고 있다" 로 기억되기 쉽다. 학습 결과의
메타데이터(`fine_tune_from` 이 비어 있음)를 보고서야 알았다.

| 라운드 | 데이터 구성 | 결과 |
|---|---|---|
| r5 | 현장 라벨셋 ×4 반복 + 웹셋 (7 종 id 로 재매핑), r4 에서 fine-tune | 검증 점수 상승, 배경을 `others` 로 잡는 회귀 → 미배포 |
| r6 | r5 구성에서 웹셋의 `others` 포함 이미지 제외 + **현장 배경 음성** | 회귀 해소 → 배포 |

- **반복 가중.** 현장 라벨셋이 웹셋보다 훨씬 작다. 그대로 합치면 웹셋이 지배한다.
  이미지 복사 없이 목록 파일에서 현장셋을 4 번 반복해 비중을 맞췄다.
- **배경 음성 샘플.** 연속 녹화에서 두 모델 모두 아무것도 잡지 않은 프레임을 골라
  박스 0 인 이미지로 넣었다. 라벨링 비용이 없다. 다만 이 방법은 "모델이 못 본 새" 가
  음성으로 섞여 들어갈 수 있다는 약점을 안고 있다.
- **검증셋은 그대로.** 합본 뒤에도 검증은 현장 라벨셋의 검증 분할로 한다. 기준이
  바뀌면 이전 라운드와 비교할 수 없다.
- **검증 점수와 배포 판단은 별개.** r5 는 promote gate 를 통과할 점수였다. 배포를
  막은 것은 같은 녹화본에 돌려 본 오프라인 비교였다
  ([`perception.md`](./perception.md) §8).

---

## Audio (LS Project 5)

### 클래스 (12-class head)

head 라벨은 12 클래스다. 조류 4 종(crow, magpie, pigeon, sparrow)과 others, 그리고 새가
아닌 소리 7 개(machinery, human_voice, wind, rain, insects, vehicle, silence)로 이루어진다. 세그먼트 라벨링(시간 구간)이라 파일 자체보다 각 세그먼트가
학습 단위다.

### 파일 구조 (export)

```
<out>/
  wav/<task_id>_<orig_name>.wav
  segments.csv                          (task_id, wav_relpath, start_sec, end_sec, label, annotator, updated_at, annotation_id)
  classes.txt                            (LS label_config 순서 = cls_id 인덱스)
```

`segments.csv` 는 종별 클립 추출과 balanced batch 샘플링에 그대로 쓰인다.

### 학습 (YAMNet head fine-tune)

- YAMNet base (TFLite, freeze)가 1024-dim embedding 을 낸다.
- Dense head 만 fine-tune 해서 ONNX 로 export 한다. 구조는 Dense(256, ReLU) →
  dropout(0.3) → softmax(N) 이다.
- 종별 300+ 클립이 목표다. non-event(농기계/바람/비/사람 목소리/무음)도 같은 양으로
  라벨링한다.

`train_yamnet.sh` 가 한 번에 돌리는 순서다.

```
1) LS project 5 export → segments.csv + wav/
2) YAMNet embedding 추출 + Dense head 학습
3) head.onnx + labels.txt + metadata.json 저장
4) promote_gate.py — 이전 latest 대비 final_val_accuracy 검증
5) 통과 시 ~/models/yamnet-latest 새 stamp symlink
```

### 필드 녹음 acoustic 미스매치

Audio 데이터는 야외 필드 녹음 위주로 수집되었다. 학습 데이터와 시연장 스피커 재생
사이에는 acoustic 도메인 미스매치가 있다.

- 야생 콜: 원거리 (감쇠 + 반향), 자연 배경음 (바람/나뭇잎/곤충)
- 시연장 재생: 근거리 스피커, 실내 반향, HVAC / 사람 목소리 배경

이 미스매치는 시연 환경에서 재현율을 떨어뜨린다. 실효가 있는 개선은 시연장에서 직접
녹음한 augment 클립을 다음 사이클에 추가하는 것이다.

---

## Ontology 매핑 (birds.v1.yaml)

vision 과 audio 두 모달리티는 학습 시점에는 각자 독립적으로 라벨링된다 (LS Project
6 과 5). 배포 시점에는 두 모델의 출력을 같은 `species.id` 로 정렬해 late fusion 이
가능하게 한다.

```yaml
species:
  - id: 0
    key: crow
    kr: 까마귀
    domain: harmful_bird
    vision_cls_id: 0
    audio_class_key: null            # audio 미학습이면 null
    color: "#1f2937"
    display_order: 2
    predator_sound: bird_alert_crow.mp3
```

원칙:

- **perception 은 객관적인 종 분류만 출력한다.** 도메인 라벨(harmful/safe)은 정책
  레이어가 정한다 (species_active 정책 테이블).
- `vision_cls_id` / `audio_class_key` 는 모달리티별로 독립 학습한 모델의 출력 인덱스다.
  ontology 는 같은 `species.id` 로 두 모달리티를 잇는다 (late fusion 공유 키).
- 종을 추가·삭제하거나 도메인을 바꾸면 `ontology_version` 을 올린다. DB 의
  `fusion_matches.ontology_version` FK 로 역추적한다 (KOLAS 데이터 무결성).

---

## Promote Gate (metric 회귀 방지)

새 학습 산출물이 이전 latest 대비 성능이 하락하면 latest symlink 를 갱신하지 않는다.

```
python infra/training/promote_gate.py \
  --kind vision \
  --new  ~/models/yolo-<STAMP>/metadata.json \
  --prev ~/models/yolo-latest/metadata.json
```

정책:

- vision: `val_map50_95` (없으면 `map50_95` / `final_val_map50_95` 로 fallback)
- audio: `final_val_accuracy`
- tolerance: 기본값 0.02 (2 %p). `delta < -tolerance` 이면 exit 1 이다 (승격 실패,
  배포 건너뜀).
- 이전 파일이 없거나 필드가 없으면 승격한다 (첫 학습 / 스키마 변경).

배포 파이프라인은 gate 가 실패하면 stamp 디렉토리는 남기되 `latest` 로는 승격하지
않는다. 운영 배포는 이전 모델을 유지한다.

---

## 협력 라벨링 팀

두 프로젝트 모두 정규 라벨링 팀과 협업한다. 역할 분담은 다음과 같다.

- 1차 라벨링: 박스 + 클래스 (vision) / 세그먼트 + 클래스 (audio)
- 2차 검수: 경계 케이스 재확인, hard negative 후보 추가 표시
- 재학습 사이클 리뷰: 오탐 케이스를 재라벨링 대기열에 등록

라벨링 규모가 커지면서 자동화 도구도 개선했다.

- LS URL-encoded 파일명 처리 (`pull_ls_vision.py::_image_source`): 한글 파일명
  `%EC%B0%B8%EC%83%88_29.jpg` 를 `unquote()` 로 raw UTF-8 로 복원한다.
- 결정론적 train/val 분할: task_id 해시(MD5 앞 8자)로 안정적으로 재현한다. 같은 task 는
  다시 실행해도 같은 split 에 들어간다.
- cancelled annotation 건너뛰기 (기본값): `--include-cancelled` 를 줄 때만 포함한다.
