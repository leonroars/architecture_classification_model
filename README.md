# Architectural Style Classification (건축 양식 분류 모델)

본 프로젝트는 2022년 2학기 **'비즈니스 프로그래밍(Business Programming)'** 프로젝트의 일환으로 진행된 딥러닝 프로젝트입니다. 
총 25가지의 다양한 건축 양식(Architectural styles) 이미지를 딥러닝 모델(CNN)을 통해 학습시키고 분류하는 것을 목표로 합니다.

## 🗂 데이터셋 (Dataset)

* **경로**: `testdataset/`
* **규모**: 25개 클래스(건축 양식), 총 5,319장 이미지 파일
* **클래스 예시**: Achaemenid architecture, Bauhaus architecture, Byzantine architecture, Gothic architecture 등

## 📂 프로젝트 구조 및 파일 설명

본 리포지토리는 다음과 같은 주요 파일들로 구성되어 있습니다.

* **`architecture_classification_model.ipynb`**
  * 이미지 데이터의 크기 조정(Resize) 등의 전처리를 수행하는 핵심 노트북입니다.
  * Keras `Sequential` 모델을 구축하여 이미지를 학습시키고 분류하는 전반적인 훈련 및 검증 코드가 포함되어 있습니다.
* **`rename_dataset_script.ipynb`**
  * 수집된 초기 데이터셋의 전처리를 돕는 데이터 관리용 스크립트입니다.
  * 이미지 파일의 이름을 직관적인 형식(`건축양식_숫자.jpg`)으로 일괄 변경합니다.
* **`tf_mnist_test.py`**
  * 본격적인 인공지능 프로젝트 시작 전, 로컬 TensorFlow 환경이 정상적으로 작동하는지 확인하기 위해 가볍게 작성된 MNIST 데이터셋 훈련 테스트 스크립트입니다.

## 🛠 기술 스택 (Tech Stack)

* **언어**: Python 3
* **기계학습 및 딥러닝**: TensorFlow (Keras), Scikit-learn
* **데이터 전처리 및 시각화**: Pandas, Matplotlib, Seaborn

## ✅ 해결된 이슈 및 개발 노트 (Resolved Issues & Notes)

* **(해결됨)** 기존 `architecture_classification_model.ipynb`에서 발생한 모델 출력층 차원 불일치(`[32, 25] vs [512, 1]` shape mismatch) 에러는, 모델의 최종 출력층(Dense) 노드 수를 실제 클래스 개수인 25개로 올바르게 맞추어(`Dense(units=25, activation='softmax')`) 정상적으로 작동하도록 수정되었습니다.
