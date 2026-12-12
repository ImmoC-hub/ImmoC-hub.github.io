# immoc-hub.github.io

Seunghyun Im의 개인 웹사이트 (GitHub Pages + Jekyll).

## 블로그 글 쓰기
`_posts/` 폴더에 `YYYY-MM-DD-제목.md` 파일을 만들면 끝.

```markdown
---
title: "글 제목"
tags: [project, network]
summary: "목록에 보일 한 줄 요약 (선택)"
---

본문을 마크다운으로 자유롭게.
```

## 논문 추가
`_data/publications.yml`에 항목 추가 (최신순). 맨 끝의 `[]`는 지워야 함.

## 구조
- `index.html` — 홈 (Research / Projects / Path / Publications / Blog / Contact)
- `blog/index.html` — 블로그 목록
- `_layouts/` — 공통 레이아웃, 글 레이아웃
- `assets/css/style.css` — 네온 디자인
