2단계의 템플릿은 `comments` 속성이 `true`인 페이지에서 위젯을 표시합니다.

#### 단일 페이지

페이지의 Markdown 파일 상단 front matter에 `comments: true`를 추가합니다:

[inline-code-attrs-start title = '페이지 Front Matter'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
---

# Page title
[inline-code-end]

#### 폴더 내 모든 페이지

meta 플러그인은 폴더와 그 하위 폴더의 모든 페이지에 front matter를 적용합니다. Material for MkDocs 9.6.0 이상에 포함되어 있습니다. `mkdocs.yml`에서 활성화합니다:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
plugins:
  - search
  - meta
[inline-code-end]

MkDocs는 `plugins` 설정이 없을 때만 기본적으로 `search` 플러그인을 활성화하므로, 검색창을 유지하려면 `search`를 명시적으로 나열해야 합니다.

폴더에 `.meta.yml`이라는 파일을 생성합니다. 예를 들어 `docs/guides/.meta.yml`:

[inline-code-attrs-start title = 'docs/guides/.meta.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
comments: true
[inline-code-end]

폴더 내 특정 페이지에서 댓글을 비활성화하려면 해당 페이지의 front matter에 `comments: false`를 설정합니다.

#### 모든 페이지

meta 플러그인 없이 모든 페이지에 댓글을 표시하려면 `overrides/partials/comments.html`의 첫 번째 줄을 다음으로 교체합니다:

[inline-code-attrs-start title = '모든 페이지에 대한 조건'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.meta.comments != false %}
[inline-code-end]

front matter에 `comments: false`를 설정한 페이지에는 위젯이 표시되지 않습니다. blog 플러그인이 생성하는 게시글 목록 페이지는 comments partial을 포함하지 않는 템플릿을 사용하므로, 위젯은 블로그 게시글에는 표시되지만 목록 페이지에는 표시되지 않습니다.

#### 사이트 미리보기

`mkdocs serve`로 로컬 서버를 시작하고 댓글이 활성화된 페이지를 엽니다. 페이지 콘텐츠 아래에 위젯이 표시됩니다.

로컬 미리보기와 게시된 사이트는 페이지에 대해 동일한 `urlId`를 사용하므로, 미리보기에서 작성된 댓글은 게시된 페이지의 스레드에 추가됩니다.