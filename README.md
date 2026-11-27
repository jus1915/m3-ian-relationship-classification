# Panoramic Radiography — Third Molar & Nerve Segmentation Data Pipeline

치과 파노라마 X선 영상에서 **하악 제3대구치(사랑니, M3)**와 **하치조신경(IAN)**을 분할하기 위한 학습 데이터 전처리 파이프라인입니다. (석사 과정, IIPLab)

## 배경

사랑니 발치 전에는 치근과 하치조신경 사이의 거리를 확인해야 신경 손상 위험을 판단할 수 있습니다.
이 프로젝트는 두 구조를 자동으로 분할하는 모델을 학습하기 위해, 폴리곤 형태의 원본 어노테이션을 분할 학습용 마스크로 변환합니다.

## 파이프라인

```
환자별 폴더 (img/, ann/*.json)
    ↓  img_ann_merge.py        영상과 어노테이션을 하나의 폴더로 통합
    ↓  check_class_points.py   클래스 이름과 폴리곤 좌표 검증
    ↓  make_mask.py            M3, IAN 폴리곤 → 이진 마스크 생성
                               좌/우 관심 영역(ROI)을 여유 비율(1.5배)로 크롭
학습용 영상·마스크 쌍
```

## 주요 처리

- **어노테이션 파싱**: JSON의 객체별 클래스(`classTitle`)와 외곽 폴리곤 좌표(`points.exterior`)를 읽어 클래스별 마스크로 래스터화
- **클래스 매핑**: FDI 치아 번호 `#38`(좌측 사랑니), `#48`(우측 사랑니)과 `Lt.N`, `Rt.N`(좌/우 하치조신경)을 M3 마스크와 IAN 마스크로 분리
- **좌우 분리 ROI 크롭**: 파노라마 영상은 해상도가 크고 관심 구조가 좌우 하악에 작게 있으므로, 사랑니 바운딩 박스 중심에서 1.5배 여유를 둔 영역을 좌/우 각각 잘라 학습 효율을 높임. 영상 경계를 벗어나는 경우는 제외
- **겹침 영역 계산**: M3와 IAN 마스크의 교집합을 구해 사랑니와 신경이 맞닿는 위험 영역 분석에 활용
- **한글 경로 대응**: `np.fromfile` + `cv2.imdecode`로 Windows 한글 경로의 영상을 안전하게 로드

## 코드 구성

| 파일 | 역할 |
|---|---|
| `data handling/img_ann_merge.py` | 환자별 영상과 어노테이션 통합 |
| `data handling/check_class_points.py` | 어노테이션 클래스와 좌표 확인 |
| `data handling/reading_json_file.py` | 데이터 폴더 구조 확인 |
| `data handling/make_mask.py` | 분할 마스크 생성과 ROI 크롭 |
| `data handling/useful_codes.py` | 영상 처리 유틸리티 |

## 참고

- 의료 데이터는 기관 보안 정책에 따라 포함하지 않습니다.
- 분할 모델 학습 결과: `TODO`

## 기술 스택

Python, OpenCV, NumPy, Pillow
