---
name: new-book-chapter
description: 책 폴더를 새로 만들거나 장(chapter) 폴더를 추가할 때 사용
---

# 새 책 / 장 추가하기

## 1. 책 폴더가 없는 경우

- 위치: `books/{book-slug}/`
- `books/_templates/book-README.md`를 복사해 `README.md`로 만듭니다.
- 책 제목, 저자, 출판사, 읽는 기간, 코드 출처를 물어보고 채웁니다. 모르면 자리표시자를 그대로 둡니다.
- 루트 `README.md`의 "Books" 표와 `books/README.md`의 Index에 행을 추가합니다.

## 2. 장 폴더 만들기

- 위치: `books/{book-slug}/{NN}-{chapter-topic}/`
- `NN`은 기존 장 번호 다음 두 자리 숫자입니다.
- `books/_templates/chapter-README.md`를 복사해 `README.md`로 만듭니다.
- 책 `README.md`의 장별 진도 표에 행을 추가합니다.
- 실습 코드가 있을 때만 `.ipynb` 등 파일을 장 폴더에 둡니다.

## 규칙

- 책 본문이나 그림을 레포에 복사하지 않습니다. 요약과 실습만 남깁니다.
- 대화는 한글로 하고, README는 영어로 씁니다.
