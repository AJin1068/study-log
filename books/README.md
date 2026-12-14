# 책

책 한 권 = 폴더 하나입니다. 장마다 하위 폴더를 만들어 실습 코드와 메모를 남깁니다.

```
books/
├── _templates/
│   └── chapter-README.md     장 단위 템플릿
└── {book-slug}/              영문 소문자 kebab-case, 예: hands-on-llm
    └── {NN}-{chapter-topic}/ 장마다 폴더 하나
        ├── README.md         장 요약과 리뷰
        └── *.ipynb           실습 코드 (있는 경우에만)
```

책마다 README는 만들지 않습니다. 책 정보는 루트 `README.md`와 아래 목차에 적습니다.

## 새 책 추가하기

1. `books/{book-slug}/` 폴더를 만듭니다.
2. 각 장마다 `{NN}-{chapter-topic}/` 폴더를 만들고, `_templates/chapter-README.md`를 복사해 넣습니다.
3. 루트 `README.md`와 아래 목차에 책을 추가합니다.

## 목차

| 책 | 저자 | 상태 |
|----|------|------|
| [핸즈온 LLM](hands-on-llm/) | Jay Alammar, Maarten Grootendorst | 🟡 |
