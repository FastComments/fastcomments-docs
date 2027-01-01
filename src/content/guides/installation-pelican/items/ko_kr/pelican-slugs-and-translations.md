템플릿은 아티클의 slug를 댓글 스레드의 [urlId](/guide-customizations-and-configuration.html#url-id)로 사용합니다. 아티클의 날짜나 카테고리가 변경되거나 `ARTICLE_URL` 설정을 변경해도 스레드는 아티클에 계속 연결되어 있습니다.

#### Slug 변경하기

기본적으로 Pelican은 아티클에 slug가 설정되어 있지 않으면 제목에서 slug를 생성합니다. 제목을 변경하면 slug도 변경되며, 아티클은 새로운 빈 스레드를 로드하게 됩니다. slug를 고정하려면 아티클의 메타데이터에서 `Slug` 필드를 설정하세요:

[inline-code-attrs-start title = '고정된 Slug를 가진 아티클'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Title: My Article
Date: 2026-01-15 10:00
Slug: my-article
[inline-code-end]

이전 slug로 작성된 댓글은 해당 slug 아래에 그대로 유지됩니다.

#### 번역된 아티클

Pelican은 동일한 slug를 가지고 `lang` 값이 다른 아티클들을 서로의 번역본으로 취급합니다. 번역본들이 slug를 공유하기 때문에, 아티클의 모든 언어 버전은 동일한 댓글 스레드를 표시합니다.

각 언어에 고유한 스레드를 부여하려면 `theme_overrides/article.html`의 `urlId` 줄을 다음과 같이 변경하세요:

[inline-code-attrs-start title = '언어별 스레드 분리'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
        urlId: {{ (article.slug ~ "-" ~ article.lang)|tojson }},
[inline-code-end]

사이트가 댓글을 받기 전에 이 선택을 하세요. 나중에 `urlId` 형식을 변경하면 아티클이 기존 스레드와 연결이 끊어집니다.

`ARTICLE_TRANSLATION_ID`를 `slug`가 아닌 다른 필드로 설정하면, 번역본들이 서로 다른 slug를 가질 수 있으며 각 slug는 자체 스레드를 갖게 됩니다.