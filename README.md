# 의약품 공정 데이터 분석 실습 데이터 (합성)

「AI기반 의약품 공정 최적화 및 생산품질 데이터 분석 실무」 교육 과정 실습용 데이터입니다.

## 중요: 이 데이터는 전부 시뮬레이션으로 만든 합성 데이터입니다

실제 제조 배치 기록이 아닙니다. 특정 기업, 제품, 설비의 데이터가 아니며
실제 공정 성능을 나타내지 않습니다. 교육 목적 외로 쓰지 마십시오.

## 파일

| 파일 | 행 | 내용 | 사용 일차 |
|---|---|---|---|
| `data/day1_batch_record.csv` | 5,000 | 정제 생산 배치 기록 (표기 흔들림·결측 포함) | 1일차 EDA |
| `data/day2_qc_inspection.csv` | 3,000 | QC 검사 기록 | 2일차 전처리·SPC |
| `data/day3_batch_record.csv` | 10,000 | 배치 기록 확장본 | 3일차 머신러닝 |
| `data/day4_process_sensor.csv` | - | 공정 센서 데이터 | 4일차 이상탐지 |
| `data/day5_sensor_timeseries.csv` | - | 센서 시계열 | 5일차 LSTM |
| `data/day5_tablet_labels.csv` | - | 정제 외관 검사 라벨 | 5일차 CNN |
| `data/day6_annotations.csv` | - | 결함 위치 주석 | 6일차 YOLO |
| `data/day6_image_index.csv` | - | 이미지 색인 | 6일차 |
| `data/day6_process_runs.csv` | - | 공정 실행 기록 | 6일차 리포트 |
| `data/day6_process_meta.json` | - | 공정 메타 정보 | 6일차 |
| `data/day5_tablet_images.zip` | 5,000장 | 정제 외관 이미지 (128x128 jpg) | 5일차 CNN |
| `data/day6_tablet_detect.zip` | 3,000장 | YOLO 학습용 검사대 이미지와 라벨 | 6일차 YOLO |
| `data/day6_yolo_best.pt` | - | 미리 학습해 둔 YOLO 가중치 | 6일차 |

## 불러오는 법

```python
import pandas as pd

BASE = "https://raw.githubusercontent.com/YunseobShin/ksa-biohealth-ai-data/main/data/"
df = pd.read_csv(BASE + "day1_batch_record.csv", parse_dates=["batch_date"])
print(df.shape)   # (5000, 15)
```

Google Colab 에서 별도 준비 없이 위 두 줄로 바로 읽힙니다.

**각 일차 실습 노트북의 맨 앞 「0-1. Colab 준비」 셀이 그날 필요한 파일을 알아서 받아 옵니다.**
직접 내려받을 일은 없습니다.

이미지 묶음(zip)은 이렇게 풉니다.

```python
import urllib.request, zipfile
urllib.request.urlretrieve(BASE + "day5_tablet_images.zip", "day5_tablet_images.zip")
zipfile.ZipFile("day5_tablet_images.zip").extractall(".")
```

## 1일차 데이터 사전 (day1_batch_record.csv)

| 컬럼 | 의미 | 단위 | 분류 |
|---|---|---|---|
| `batch_id` | 배치 고유번호 | - | 식별자 |
| `batch_date` | 배치 시작 일시 | 일시 | 식별자 |
| `product` | 품목 코드 | - | 층화 |
| `line` | 생산 라인 | - | 층화 |
| `mixing_time_raw` | 혼합 시간 원본 기록 (일부 초 단위 문자) | 분 또는 초 | CPP |
| `mixing_time_min` | 혼합 시간 정리본 | 분 | CPP |
| `blend_rsd` | 혼합 균일도 상대표준편차 | % | CQA |
| `granulation_temp` | 과립 건조 온도 | °C | CPP |
| `granule_moisture_pct` | 과립 수분 (일부 % 문자, ND 표기) | % | CPP |
| `compression_force_kn` | 타정 압축력 | kN | CPP |
| `assay_pct` | 함량 (ND 표기 포함) | % | CQA |
| `hardness_n` | 정제 경도 | N | CQA |
| `dissolution_pct` | 용출률 30분 | % | CQA |
| `disintegration_min` | 붕해 시간 | 분 | CQA |
| `qc_result` | 최종 QC 판정 | PASS/FAIL | 라벨 |

표기 흔들림과 결측은 전처리 실습을 위해 **의도적으로 넣은 것**입니다.

## 라이선스

CC0 1.0 (퍼블릭 도메인). 합성 데이터이므로 자유롭게 쓰셔도 됩니다.
