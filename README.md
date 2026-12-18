# 💻 Python Programming Practice

> 📒 2026학년도 1학년 2학기 **Python 프로그래밍** 수업에서 실습한 코드를 모아 둔 저장소입니다.

---

## 🛠️ 개발 환경

| 항목 | 내용 |
| - | - |
| 🔦 언어 | Python 3.14 |
| 🔨 IDE | Visual Studio Code |
| 🛠️ 버전 관리 | Git, GitHub |
| 📦 주요 라이브러리 | requests, python-dotenv, pandas, streamlit, transformers, torch, torchvision, Pillow |

---

## 📁 폴더 구성

| 폴더 | 내용 |
| - | - |
| `00_io` | 입출력 (`input`, `print`, `map`) |
| `01_datatype` | 자료형 (숫자, 불리언, 문자열, 인덱싱, 슬라이싱) |
| `02_operator` | 연산자 (산술, 비교, 논리, 비트, 멤버십, 삼항) |
| `03_control` | 제어문 (`if`, `match`, `while`, `for`) |
| `04_collection` | 컬렉션 (리스트, 튜플, 딕셔너리, 집합) |
| `05_function` | 함수 (전역/지역 변수, 인자 전달, 재귀) |
| `06_module` | 모듈, 패키지 |
| `07_class` | 클래스 (생성자, 클래스 변수/메소드, 상속, 오버라이딩, 다형성) |
| `08_exception` | 예외 처리, 예외 발생 |
| `09_file` | 파일 읽기/쓰기, JSON 직렬화/역직렬화 |
| `10_db` | SQLite 데이터베이스 |
| `11_openapi` | Open API 호출 (`requests`) |
| `12_web` | Streamlit 웹앱 기초 |
| `13_openapi_project` | **프로젝트**: 나이스 급식 API + SQLite + Streamlit |
| `14_ai` | Hugging Face 모델 사용, 파인 튜닝 (텍스트 분류, 텍스트 생성, 이미지 분류) |
| `15_ai_text_project` | **프로젝트**: 급식 리뷰 긍정/부정 분석 (AI + DB + Web) |
| `16_ai_image_project` | **프로젝트**: 캐릭터 이미지 분류 (뽀로로 / 크롱 / 포비) |
| `17_ai_test` | 재활용 쓰레기 이미지 분류 모델 학습 + 웹 화면 |

---

## ▶️ 실행 방법

### 1. 패키지 설치

```bash
pip install requests python-dotenv pandas streamlit transformers torch torchvision pillow
```

### 2. `.env` 파일 만들기

API 키는 저장소에 올리지 않았습니다. 필요한 폴더에 `.env` 파일을 만들고 키를 넣어 주세요.

```
DATA_API_KEY=공공데이터포털_키      # 11_openapi
NEIS_API_KEY=나이스_교육정보_키     # 13_openapi_project, 15_ai_text_project
HF_TOKEN=허깅페이스_토큰            # 14_ai
```

### 3. 실행

```bash
python 00_io/ex1.py                       # 일반 예제
streamlit run 13_openapi_project/app.py   # 웹 프로젝트
```

---

## ⚠️ 저장소에 없는 파일

| 파일 | 이유 | 만드는 방법 |
| - | - | - |
| `.env` | API 키 보호 | 위의 2번 참고 |
| `model/` 폴더 | 용량이 커서 GitHub에 올릴 수 없음 (최대 478MB) | `14_ai/ex2.py`, `ex4.py`, `ex7.py`, `17_ai_test/ai.py`를 실행해 학습 |
| `*.db` | 실행하면 자동 생성 | - |

15, 16번 프로젝트는 14번에서 학습한 모델을 각 폴더의 `model/`로 복사해서 사용합니다.

- `15_ai_text_project/model/`: 14번 `ex2.py`로 학습한 감정 분류 모델
- `16_ai_image_project/model/`: 14번 `ex7.py`로 학습한 이미지 분류 모델
