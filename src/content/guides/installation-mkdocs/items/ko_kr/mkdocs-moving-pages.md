페이지의 댓글 스레드는 [urlId](/guide-customizations-and-configuration.html#url-id)로 식별되며, 이 가이드의 템플릿은 페이지 경로로부터 이를 생성합니다. 페이지 제목이나 사이트 도메인을 변경해도 스레드에는 영향을 주지 않습니다.

Markdown 파일의 이름을 바꾸거나 이동하거나, `use_directory_urls` 설정을 변경하면 경로가 변경됩니다. 그러면 페이지는 새로운 빈 스레드를 로드합니다. 기존 댓글은 이전 경로 아래에 유지됩니다.

페이지를 이동할 때 스레드를 유지하려면, 이동된 페이지의 front matter에서 `comments_id`를 이전 경로로 설정하세요:

[inline-code-attrs-start title = '이동된 페이지의 Front Matter'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
comments_id: /guide/install/
---
[inline-code-end]

값은 선행 및 후행 슬래시를 포함하여 이전 `urlId`와 정확히 일치해야 합니다. `docs/guide/install.md`에서 생성된 페이지의 경우 값은 `/guide/install/`입니다. `use_directory_urls`가 `false`이면 값은 `/guide/install.html`입니다.

`comments_id`는 이 가이드의 템플릿에서 정의된 속성이며 MkDocs 설정이 아닙니다. 동일한 `comments_id`를 가진 두 페이지는 동일한 스레드를 표시합니다.