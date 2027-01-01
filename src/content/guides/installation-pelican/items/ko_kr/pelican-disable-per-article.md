Pelican은 템플릿에서 커스텀 메타데이터를 사용할 수 있게 해줍니다. 이 가이드의 템플릿은 `comments`라는 이름의 메타데이터 필드를 읽고, 그 값이 `false`이면 위젯을 제외합니다.

Markdown 아티클에서는 파일 상단의 메타데이터에 필드를 추가합니다:

[inline-code-attrs-start title = 'Markdown 아티클'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Title: My Article
Date: 2026-01-15 10:00
Slug: my-article
Comments: false

The content of the article.
[inline-code-end]

reStructuredText 아티클에서는 필드 목록(field list) 문법을 사용합니다:

[inline-code-attrs-start title = 'reStructuredText 아티클'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
My Article
##########

:date: 2026-01-15 10:00
:slug: my-article
:comments: false

The content of the article.
[inline-code-end]

댓글을 끄면 아티클에서 위젯이 제거됩니다. 기존 댓글은 삭제되지 않으며, 해당 필드를 제거하면 다시 표시됩니다.

댓글을 기본적으로 끄려면 `pelicanconf.py`의 `DEFAULT_METADATA`에 필드를 설정하고, 댓글이 활성화되어야 하는 각 아티클에 `Comments: true`를 추가합니다:

[inline-code-attrs-start title = 'pelicanconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
DEFAULT_METADATA = {
    "comments": "false",
}
[inline-code-end]