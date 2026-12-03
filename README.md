# watch-blog

시계에 관한 기록을 담는 Astro 블로그. `main` 브랜치에 푸시하면 GitHub Actions가 빌드해 GitHub Pages에 올립니다.

- 사이트: <https://jdskdi2.github.io/watch-blog/>
- 프레임워크: Astro 4
- 배포: `.github/workflows/deploy.yml`

## 글 추가하기

`src/pages/posts/` 에 마크다운 파일을 만들고 아래 frontmatter를 채우면 목록과 페이지가 자동으로 생깁니다.

```markdown
---
layout: ../../layouts/PostLayout.astro
title: "글 제목"
description: "목록에 보일 한 줄 소개"
pubDate: 2026-12-03
brand: "Hamilton"
collection: "Jazzmaster Open Heart"
tags: ["해밀턴", "재즈마스터"]
---

본문...
```

`src/pages/index.astro` 가 `src/pages/posts/*.md` 를 읽어 `pubDate` 최신순으로 목록을 만듭니다.

