이 코드는 댓글 스레드를 식별하는 `urlId`를 아티클의 경로로 설정합니다. 예를 들어, `https://docs.example.com/docs/set-up-billing`에 있는 아티클의 `urlId`는 `/docs/set-up-billing`입니다. 쿼리 파라미터, URL 해시, 도메인은 이 값에 포함되지 않습니다.

- 아티클의 슬러그를 변경하면 경로가 변경되며, 해당 아티클에는 새로운 빈 스레드가 표시됩니다. Document360의 리다이렉트 규칙은 댓글을 옮기지 않습니다. 제목만 변경하는 경우에는 슬러그가 변경되지 않습니다.
- 기본 언어의 아티클은 URL에 언어 코드가 있거나 없는 두 가지 형태로 접근 가능할 수 있습니다. 예를 들어 `/docs/en/set-up-billing`과 `/docs/set-up-billing`입니다. 코드는 경로에서 기본 언어 코드를 제거하여 두 URL이 동일한 스레드를 표시하도록 합니다.
- 다른 언어의 번역본은 경로에 언어 코드를 유지하므로, 각 번역본은 자체 스레드를 가집니다.

댓글이 작성된 후 `DEFAULT_LANGUAGE`를 변경하면 일부 아티클의 `urlId`가 변경되어 다른 스레드가 표시됩니다.

자세한 내용은 [urlId 문서](/guide-customizations-and-configuration.html#url-id)를 참조하세요.