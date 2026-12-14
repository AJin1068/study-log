# CLAUDE.md

## 대화 언어

- 사용자와의 대화, 설명, 요약은 모두 **한글**로 합니다.
- 코드 식별자, 파일명, 명령어, 기술 용어(LangChain, LangGraph 등)는 원문 그대로 씁니다.
- 레포 안에 쓰는 README·템플릿 등 문서도 **한글**로 씁니다. (노트북 셀 내용은 기존 한글 그대로 둡니다.)

## 레포 성격

인강, 책, 논문을 실습하고 리뷰하는 공부 레포입니다.

```
courses/   인강  → {platform}/{course-slug}/lectures/{NN}-{topic}/
books/     책    → {book-slug}/{NN}-{chapter-topic}/
papers/    논문  → {year}-{short-title}/ (PDF + README)
```

- 새 항목을 만들 때는 각 `_templates/` 폴더의 템플릿을 복사해서 씁니다.
- 폴더 이름은 영문 소문자 kebab-case, 회차·장 번호는 두 자리입니다.
- 노트북에서 논문 PDF를 참조할 때는 상대 경로를 씁니다. (예: `../../../../../papers/deepseek-ocr-2025/DeepSeek_OCR_paper.pdf`)

## 주의

- `.env`에는 API 키가 들어 있으므로 읽거나 출력하지 않고, 커밋하지 않습니다.
- 강의 원본 자료(영상, 강의 PDF 등)는 레포에 넣지 않습니다.
- 기존 노트북의 실행 결과 출력은 임의로 지우지 않습니다.
