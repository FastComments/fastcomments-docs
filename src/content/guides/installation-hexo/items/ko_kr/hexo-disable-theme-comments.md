많은 Hexo 테마는 서드파티 댓글 시스템 설정을 포함하고 있습니다. 테마가 이미 댓글 섹션을 렌더링하는 경우, 테마 설정에서 이를 비활성화하여 게시물에 댓글 섹션이 두 개 표시되지 않도록 하세요.

기본 테마인 `landscape`는 `disqus_shortname`이 설정되어 있거나, `valine.enable`이 `true`이고 Valine의 `appId`와 `appKey`가 설정되어 있는 경우 게시물에 댓글 섹션을 렌더링합니다. 이를 비활성화하려면 테마 설정(사이트 루트의 `_config.landscape.yml` 또는 테마 자체의 `_config.yml`)에서 `disqus_shortname` 값을 제거하고 `valine.enable`을 `false`로 설정하세요.

다른 테마의 경우, 해당 테마의 문서를 참조하여 댓글 설정 이름을 확인하세요.