# 공부 기록 (Study Log)

인강, 책, 논문을 보고 실습하고 리뷰를 남기는 레포입니다.

## 폴더 구조

```
├── courses/                            인강
│   ├── _templates/                     강의·회차 README 템플릿
│   └── {platform}/                     예: fastcampus, inflearn, udemy
│       └── {course-slug}/              강의 하나 = 폴더 하나
│           ├── README.md               강의 정보, 회차 표, 전체 리뷰
│           └── lectures/
│               └── {NN}-{topic}/       회차마다 폴더 하나 (두 자리 번호)
│                   ├── README.md       요약, 막힌 점, 회차 리뷰
│                   └── *.ipynb         실습 코드
├── books/                              책 한 권 = 폴더 하나
│   ├── _templates/                     책·장 README 템플릿
│   └── {book-slug}/
│       ├── README.md                   책 정보, 장별 진행 상황, 전체 리뷰
│       └── {NN}-{chapter-topic}/       장마다 폴더 하나 (코드가 있으면 함께)
├── papers/                             논문 한 편 = 폴더 하나
│   ├── _templates/                     논문 README 템플릿
│   └── {year}-{short-title}/
│       ├── README.md                   요약, 핵심 아이디어, 내 메모
│       └── {original}.pdf
├── requirements.txt                    공용 Python 패키지
└── .env.example                        API 키 템플릿 (.env로 복사해서 사용)
```

## 새 항목 추가하기

| 종류 | 생성 위치 | 템플릿 |
|------|-----------|--------|
| 강의 | `courses/{platform}/{course-slug}/` | `courses/_templates/course-README.md` |
| 회차 | `courses/{platform}/{course-slug}/lectures/{NN}-{topic}/` | `courses/_templates/lecture-README.md` |
| 책 | `books/{book-slug}/` (README 없이 폴더만) | 없음 |
| 장 | `books/{book-slug}/{NN}-{chapter-topic}/` | `books/_templates/chapter-README.md` |
| 논문 | `papers/{year}-{short-title}/` | `papers/_templates/paper-README.md` |

## 이름 규칙

- 폴더 이름: 영문 소문자 kebab-case, 예: `ai-agent-bible`, `deepseek-ocr-2025`
- 회차·장 폴더는 두 자리 번호로 시작, 예: `01-langchain-basic-rag`
- 노트북은 해당 회차 또는 장 폴더 안에 둡니다.
- 논문 PDF는 해당 논문 폴더에 두고, 노트북에서는 상대 경로로 참조합니다.

## 처음 설정하기

레포 루트의 `.venv` 하나를 모든 항목에서 함께 씁니다. 항목의 패키지가 공용 패키지와 충돌할 때만 별도 환경을 만듭니다.

[uv](https://docs.astral.sh/uv/)를 쓰면 (권장, 빠르고 패키지 캐시를 공유합니다):

1. `uv venv .venv`
2. 가상환경 활성화
   - Mac: `source .venv/bin/activate`
   - Windows: `.venv\Scripts\activate`
3. `uv pip install -r requirements.txt`
4. `.env.example`을 `.env`로 복사하고 API 키를 입력
5. 실행: `jupyter notebook`

uv를 쓰지 않으면 1번과 3번을 `python -m venv .venv`와 `pip install -r requirements.txt`로 바꿔 실행합니다.

### 항목별 패키지

- 강의나 책에 추가 패키지가 필요하거나 버전이 충돌하면, 해당 항목 폴더에 `requirements.txt`를 둡니다.
- 버전이 충돌하지 않을 때만 공용 `.venv`에 설치합니다. 충돌하면 레포 밖에 별도 환경을 만듭니다. 예: `uv venv C:\Users\<you>\.venvs\<name>`

## 목차

### 인강

| 플랫폼 | 강의 | 완료 회차 | 상태 |
|--------|------|-----------|------|
| Fastcampus | [AI Agent 바이블 : n8n부터 LangGraph까지, 멀티 에이전트의 모든 것](courses/fastcampus/ai-agent-bible/) | 2 | 🟡 |

### 책

| 책 | 저자 | 상태 |
|----|------|------|
| [핸즈온 LLM](books/hands-on-llm/) | Jay Alammar, Maarten Grootendorst | 🟡 |

### 논문

| 논문 | 발표 | 읽음 |
|------|------|------|
| [DeepSeek OCR](papers/deepseek-ocr-2025/) | arXiv 2025 | ✅ |
