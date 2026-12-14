# 책

책 한 권 = 폴더 하나입니다. 장마다 하위 폴더를 만들어 실습 코드와 메모를 남깁니다.

```
books/
├── _templates/
│   ├── book-README.md        책 단위 템플릿
│   └── chapter-README.md     장 단위 템플릿
└── {book-slug}/              영문 소문자 kebab-case, 예: llm-engineers-handbook
    ├── README.md             책 정보, 장별 진행 상황, 전체 리뷰
    └── {NN}-{chapter-topic}/ 장마다 폴더 하나
        ├── README.md         장 요약과 리뷰
        └── *.ipynb           실습 코드 (있는 경우에만)
```

## 새 책 추가하기

1. `books/{book-slug}/` 폴더를 만듭니다.
2. `_templates/book-README.md`를 복사해 `README.md`로 두고 내용을 채웁니다.
3. 각 장마다 `{NN}-{chapter-topic}/` 폴더를 만들고, `_templates/chapter-README.md`를 복사해 넣습니다.

## 목차

| 책 | 저자 | 상태 |
|----|------|------|
| (아직 없음) | | |
