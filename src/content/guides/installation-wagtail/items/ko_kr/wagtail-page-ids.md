댓글 스레드는 Wagtail 페이지 ID로 식별되므로, 스레드는 페이지 레코드를 따라갑니다.

- 페이지를 이동하거나 slug를 변경해도 ID는 유지됩니다. 페이지는 자신의 댓글을 유지합니다.
- 페이지를 복사하면 새 ID를 가진 새 페이지가 생성됩니다. 복사본은 빈 스레드로 시작하며, 원본 페이지는 자신의 댓글을 유지합니다.
- 페이지의 별칭(alias)은 자체 ID를 가진 별도의 페이지입니다. 별칭은 자체 스레드를 가집니다.

#### 번역된 페이지

Wagtail에서 페이지의 각 번역본은 자체 ID를 가진 별도의 페이지입니다. 따라서 기본적으로 각 번역본은 자체 댓글 스레드를 가집니다.

동일한 페이지의 번역본들은 동일한 `translation_key` 값(UUID)을 공유합니다. Wagtail의 `simple_translation` 모듈은 페이지를 다른 언어로 복사할 때 이 값을 유지합니다. 페이지의 모든 번역본에 하나의 댓글 스레드를 표시하려면 `includes/fastcomments.html`에서 번역 키를 `urlId`로 사용하세요:

[inline-code-attrs-start title = '모든 번역본을 위한 하나의 스레드'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
urlId: '{{ page.translation_key }}',
[inline-code-end]

페이지 탐색기에서 페이지를 복사하면 Wagtail이 페이지에 새로운 `translation_key`를 부여하므로, 복사본은 여전히 자체 스레드를 가집니다.

사이트에 댓글이 생기기 전에 이 값을 선택하세요. 운영 중인 사이트에서 `urlId`를 변경하면 각 페이지가 로드될 때마다 다른 스레드를 불러오게 되며, 기존 스레드의 댓글은 더 이상 표시되지 않습니다.