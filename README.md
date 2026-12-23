# 💻 Python Programming Practice

> 📒 2026학년도 1학년 2학기 **Python 프로그래밍** 수업에서 학습한 실습코드 Repository입니다.

---

## 🛠️ Development Environment

| 항목 | 내용 |
| - | - |
| 🔦Programming Language | Python |
| ✂️ Interpreter | Python 3.14 |
| 🔨 IDE | Visual Studio Code |
| 🛠️ Version Control | Git |


## 📖 Learning Contents

### 1️⃣ 자료형

* 변수 선언
* 기본 자료형 : 숫자형(정수형, 실수형), 불리언, 문자열
* 컬렉션 자료형 : 리스트, 튜플, 딕셔너리, 집합

### 2️⃣ 연산자

* 산술 연산자
* 복합 대입 연산자
* 비교 연산자
* 논리 연산자
* 비트 연산자
* 멤버십 연산자
* 삼항 연산자

### 3️⃣ 제어문

* 조건문 : if, match문(3.10이상)
* 반복문 : while, for문

### 4️⃣ 컬렉션

* 리스트
* 튜플
* 딕셔너리
* 집합

### 5️⃣ 함수

* 기본 함수
* 전역 변수, 지역 변수
* 함수 인자 전달 방식
* 재귀 함수

### 6️⃣ 모듈

* 모듈
* 패키지

### 7️⃣ 클래스

* 클래스 기초
* 생성자
* 인스턴스 변수, 메소드
* 클래스 변수, 메소드
* 상속
* 메소드 오버라이딩
* 다형성

### 8️⃣ 예외 처리

* 예외 처리
* 예외 발생

### 9️⃣ 파일

* 파일 쓰기
* 파일 읽기
* JSON 파일 직렬화, 역직렬화

### 🔟 프로젝트

* OpenAPI Project: DB(SQLite) + OpenAPI + WEB(Streamlit)
* AI Project: DB(SQLite) + AI 모델 + WEB(Streamlit)

---

## 🤖 AI 모델 안내

용량 제한과 저작권 때문에 모델 가중치(`model.safetensors`)와 이미지는 저장소에 포함하지 않았습니다.
학습 코드를 실행하면 모델이 다시 만들어집니다.

| 모델 | 원본 (Hugging Face) | 학습 코드 | 저장 위치 |
| - | - | - | - |
| 급식 리뷰 감정 분류 | [monologg/koelectra-small-v3-discriminator](https://huggingface.co/monologg/koelectra-small-v3-discriminator) | `14_ai/ex2.py` | `14_ai/model/my_sentiment_model` |
| 텍스트 생성 | [skt/kogpt2-base-v2](https://huggingface.co/skt/kogpt2-base-v2) | `14_ai/ex4.py` | `14_ai/model/my_text_generation_model` |
| 캐릭터 이미지 분류 | [google/vit-base-patch16-224](https://huggingface.co/google/vit-base-patch16-224) | `14_ai/ex7.py` | `14_ai/model/my_image_model` |
| 고객센터 질문 분류 | [monologg/koelectra-small-v3-discriminator](https://huggingface.co/monologg/koelectra-small-v3-discriminator) | `17_ai_test/ai.py` | `17_ai_test/model` |

* `15_ai_text_project/model`에는 감정 분류 모델을, `16_ai_image_project/model`에는 이미지 분류 모델을 복사해서 사용합니다.
* 이미지 모델을 학습하려면 `14_ai/dataset/` 아래 `pororo`, `crong`, `poby` 폴더에 이미지를 직접 준비해야 합니다.
* API 키는 저장소에 없으므로 `.env` 파일에 `DATA_API_KEY`, `NEIS_API_KEY`, `HF_TOKEN`을 직접 설정해야 합니다.
* `16_ai_image_project`를 실행하기 전에 `16_ai_image_project/data/captures` 폴더를 만들어야 합니다. 기존 기록의 사진은 포함되어 있지 않습니다.
