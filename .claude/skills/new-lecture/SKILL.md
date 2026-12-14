---
name: new-lecture
description: 인강 강의 폴더나 회차 폴더를 템플릿 기준으로 만들고 courses/ 목록을 갱신할 때 사용
---

# 새 인강 강의 / 회차 만들기

## 1. 강의 폴더가 없는 경우

- 위치: `courses/{platform}/{course-slug}/`
- 플랫폼 폴더명과 강의 슬러그는 영문 소문자 kebab-case로 정합니다.
- `courses/_templates/course-README.md`를 복사해 `README.md`로 만듭니다.
- 사용자에게 강의명, 플랫폼, 강사, 기간, 링크를 물어보고 채웁니다. 모르면 `{...}` 자리표시자를 그대로 둡니다.
- 루트 `README.md`의 "Courses" 표에 행을 추가합니다.

## 2. 회차 폴더 만들기

- 위치: `courses/{platform}/{course-slug}/lectures/{NN}-{topic}/`
- `NN`은 기존 회차 번호 다음 두 자리 숫자입니다.
- `courses/_templates/lecture-README.md`를 복사해 `README.md`로 만듭니다. 제목과 강의 링크를 채웁니다.
- 강의 `README.md`의 회차 표에 행을 추가합니다.

## 3. 규칙

- 노트북 파일은 회차 폴더 안에 둡니다.
- 노트북에서 논문 PDF를 참조하면 상대 경로를 씁니다. `papers/` 폴더를 기준으로 계산합니다.
- 템플릿 문서는 영어로 씁니다. 대화는 한글로 합니다.
- 기존 파일을 덮어쓰지 않습니다. 이미 있는 폴더라면 무엇이 있는지 먼저 보여주고 확인받습니다.
