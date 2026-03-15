# 🐕 Dog Detection Project (YOLO)

YOLOv5 / YOLOv8을 사용한 **개 탐지** 및 **큰 개·작은 개 구분** 프로젝트입니다.  
Stanford Dogs 데이터셋을 활용해 대형견/소형견 이진 분류와, 필요 시 **입마개(muzzle) 탐지**까지 다룹니다.

---

## 📌 프로젝트 개요

- **목적**: 영상/이미지에서 개를 탐지하고, **큰 개(big_dog)** / **작은 개(small_dog)** 로 구분
- **관련 주제**: 대형견에 대한 인식·안전 관련 자료(예: 발표 자료 `Why-so-afraid-Large-dog.pptx`)와 함께 활용 가능
- **모델**: YOLOv5, YOLOv8 (Ultralytics) 및 YOLO11 사용

---

## 📁 폴더 구조

```
project_1/
├── notebooks/                    # 실험용 Jupyter 노트북
│   ├── KYJ_YOLOv5 v1.2.1.ipynb   # YOLOv5 학습 (Stanford Dogs → big/small dog)
│   ├── WSJ_YOLOv8.ipynb          # YOLOv8 학습 (동일 태스크)
│   └── WSJ_YOLOv8(70).ipynb      # YOLOv8 학습 (에폭 등 변형)
├── muzzle_dataset/               # 입마개(muzzle) 탐지용 데이터셋 (YOLO 포맷)
│   ├── train/
│   │   ├── images/
│   │   ├── labels/
│   │   └── data.yaml             # nc: 1, names: ['muzzle']
│   └── test/
├── warnings_with_bbox/           # 탐지 결과 시각화 (바운딩 박스가 그려진 이미지)
├── KYJ_YOLOv5/                   # YOLOv5 관련 추가 리소스
├── dog_test.mp4                  # 테스트용 개 영상
├── yolo11n.pt                    # YOLO11 nano 사전학습 가중치
├── yolov8s.pt                    # YOLOv8 small 사전학습 가중치
├── Why-so-afraid-Large-dog.pptx  # 대형견 관련 발표 자료
└── README.md
```

---

## 🔧 사용 기술

| 구분 | 내용 |
|------|------|
| **프레임워크** | PyTorch, Ultralytics (YOLOv8/YOLO11) |
| **데이터** | [Stanford Dogs](https://universe.roboflow.com/igor-romanica-gmail-com/stanford-dogs-0pff9) (Roboflow), muzzle_dataset |
| **포맷** | YOLO 형식 (이미지 + txt 라벨) |
| **도구** | Roboflow, OpenCV, Albumentations(증강), Jupyter/Colab |

---

## 📓 노트북 요약

1. **KYJ_YOLOv5 v1.2.1**
   - Roboflow에서 Stanford Dogs (YOLOv5 포맷) 다운로드
   - 120개 견종을 **큰 개(0)** / **작은 개(1)** 두 클래스로 재라벨링
   - `data.yaml`에 `names: ['big_dog', 'small_dog']` 설정 후 YOLOv5 학습
   - 커스텀 하이퍼파라미터(`hyp.scratch_custom.yaml`) 사용

2. **WSJ_YOLOv8 / WSJ_YOLOv8(70)**
   - 동일 Stanford Dogs 데이터를 YOLOv8 포맷으로 다운로드
   - 같은 large_dogs 리스트 기준으로 big_dog / small_dog 이진 분류
   - Ultralytics `YOLO` API로 학습·추론

---

## 🚀 실행 방법 (개념)

1. **환경**: Python 3.8+, CUDA 가능 시 GPU 권장  
2. **설치**  
   - Roboflow: `pip install roboflow`  
   - 환경 변수 로드: `pip install python-dotenv`  
   - YOLOv8: `pip install ultralytics`  
   - YOLOv5: `git clone https://github.com/ultralytics/yolov5` 후 `pip install -r requirements.txt`  
3. **API 키 설정**: 프로젝트 루트에 `.env` 파일을 만들고 Roboflow API 키를 넣습니다.  
   - `.env.example`을 복사해 `.env`로 저장한 뒤 `ROBOFLOW_API_KEY=본인_API_키` 로 수정하면 됩니다.  
   - `.env`는 `.gitignore`에 포함되어 있어 GitHub에 올라가지 않습니다.  
4. **데이터**: 노트북 내에서 Roboflow API 키(환경 변수)로 Stanford Dogs 버전 다운로드 (muzzle_dataset은 이미 로컬 포맷)  
5. **학습/추론**: 각 노트북에서 데이터 경로와 `data.yaml` 경로만 로컬에 맞게 수정 후 셀 순서대로 실행  

---

## ⚠️ 참고

- **API 키**: Roboflow API 키는 `.env` 파일의 `ROBOFLOW_API_KEY`로 관리하며, 노트북에서는 `python-dotenv`로 불러옵니다. `.env`는 Git에 포함되지 않습니다.
- **대용량 파일**: `yolo11n.pt`, `yolov8s.pt`, `dog_test.mp4`, `muzzle_dataset`, `warnings_with_bbox` 등은 용량이 클 수 있으니 `.gitignore`에 넣거나 Git LFS 사용을 고려하세요.

---

## 📄 라이선스 / 출처

- YOLOv5: [Ultralytics/yolov5](https://github.com/ultralytics/yolov5)
- YOLOv8 / YOLO11: [Ultralytics](https://github.com/ultralytics/ultralytics)
- Stanford Dogs: Roboflow Universe (해당 프로젝트 라이선스 확인 필요)
