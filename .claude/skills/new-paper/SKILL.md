---
name: new-paper
description: 논문 PDF를 받아 papers/ 아래에 폴더와 리뷰 README를 만들 때 사용
---

# 새 논문 추가하기

## 절차

1. 논문 제목, 발표처, 연도, 원문 링크를 확인합니다. PDF 첫 페이지에서 읽을 수 있으면 직접 읽습니다.
2. 폴더 이름을 정합니다. 형식은 `{year}-{short-title}`입니다. 예: `2025-deepseek-ocr`처럼 소문자 kebab-case를 씁니다.
3. `papers/{year}-{short-title}/` 폴더를 만들고 PDF를 넣습니다.
4. `papers/_templates/paper-README.md`를 복사해 `README.md`로 만들고, 메타데이터(저자, 발표처, 원문, 파일명)를 채웁니다.
5. 요약 항목(한 줄 요약, 문제, 핵심 아이디어, 실험 결과)은 PDF를 읽고 채웁니다. 읽지 않은 부분은 비워 둡니다.
6. 루트 `README.md`의 "Papers" 표에 행을 추가합니다.

## 규칙

- 내 생각(강점, 한계, 적용 아이디어)은 사용자가 쓴 내용만 넣습니다. 추측으로 채우지 않습니다.
- 관련 실습이 있으면 `courses/`나 `books/` 폴더로 링크를 겁니다.
- 대화는 한글로 하고, README는 영어로 씁니다.
