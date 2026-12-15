# 릭의 머니 노트

직장인 재테크·절약·세금 기록 블로그입니다. 정적 HTML을 저장소 루트에 그대로 두고 Cloudflare Pages로 배포합니다. 빌드 명령이 필요 없는 구조입니다.

- 주소: https://rick-money-note.pages.dev (Cloudflare Pages 프로젝트 이름 `rick-money-note`)
- 작성자: 릭 (RICK)
- 문의: gunship0903@gmail.com

> `money-note.pages.dev`는 2026-12-16 확인 시 다른 Cloudflare 계정이 이미 쓰고 있어(301 → money.geulun.com) 이 저장소의 주소로 쓸 수 없습니다. 프로젝트 이름을 `rick-money-note`로 만들면 위 주소가 됩니다. 다른 이름이 나오면 `content/site.json`의 `base_url`만 고치고 다시 빌드하세요.

## 구조

```
content/site.json      사이트 설정 (제목, 설명, base_url, 카테고리 슬러그, 검색 소유확인 태그)
content/posts/*.md     글 원본 (frontmatter + markdown)
assets/css/style.css   스타일
assets/images/         대표·본문 이미지 (WebP 100KB 이하, 16:9)
scripts/build.py       빌드 — 루트에 HTML·sitemap·rss·robots 생성
scripts/seo-check.py   산출물 점검 (title 길이, OG, JSON-LD, sitemap/rss, 이미지 용량, 실명 노출)
```

`index.html`, `posts/`, `category/`, `sitemap.xml`, `rss.xml`, `robots.txt`, `404.html`은 `scripts/build.py`가 만드는 산출물입니다. 직접 고치지 말고 원본을 고친 뒤 다시 빌드하세요.

## 글 쓰기

`content/posts/YYYY-MM-DD-slug.md` 파일을 만들고 아래 frontmatter를 채웁니다.

```yaml
---
title: 글 제목 (검색어를 자연스럽게 포함, 60자 이내)
date: 2026-12-16 07:00
category: 연말정산·세금
tags: 태그1, 태그2
excerpt: 목록과 OG 설명에 쓰이는 2~3문장. 첫 150자 안에 핵심 키워드와 숫자.
image: assets/images/파일명.webp
image_alt: 이미지를 설명하는 문장
---
```

카테고리는 `연말정산·세금`, `생활절약`, `통장·카드`, `ETF·재테크` 네 개를 씁니다. 슬러그는 `content/site.json`의 `category_slugs`에 있습니다.

본문 이미지는 `<figure class="post-figure">`로 넣습니다. 대표 이미지 1장에 본문 2장 이상을 권장합니다.

## 빌드와 배포

```bash
python3 scripts/build.py        # 빌드
python3 scripts/seo-check.py    # 점검 (종료 코드 0이면 통과)
git add -A && git commit -m "post: ..." && git push
```

Cloudflare Pages 설정: Framework preset **None**, Build command 비움, Build output directory **/**.
