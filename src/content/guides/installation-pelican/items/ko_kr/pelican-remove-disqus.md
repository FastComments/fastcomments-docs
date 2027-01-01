`notmyidea` 테마는 `DISQUS_SITENAME`과 `SITEURL`이 모두 설정되어 있을 때 아티클에 Disqus 댓글 섹션을 표시합니다. 개발 중에는 `SITEURL`이 보통 비어 있기 때문에, Disqus 섹션은 로컬 미리보기에서는 나타나지 않고 게시된 사이트에서는 나타날 수 있습니다.

FastComments만 표시하려면 `pelicanconf.py`와 `publishconf.py` 양쪽에서 `DISQUS_SITENAME` 줄을 제거한 후 사이트를 다시 생성하세요. 이렇게 하면 테마의 Disqus 댓글 수 스크립트와 아티클 목록의 댓글 링크도 함께 제거됩니다.

`simple` 테마에는 댓글 섹션이 포함되어 있지 않습니다.

다른 테마는 자체 댓글 설정을 가질 수 있습니다. 해당 설정의 이름은 테마 문서를 참조하고, 아티클에 댓글 섹션이 두 개 표시되지 않도록 비활성화하세요.