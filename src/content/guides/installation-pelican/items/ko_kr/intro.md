이 가이드는 Pelican으로 구축된 사이트의 아티클에 FastComments 실시간 댓글 위젯을 추가하는 방법을 설명합니다.

Pelican은 정적 페이지를 생성하며 댓글을 저장하지 않습니다. 기본 테마인 `notmyidea`는 Disqus를 기본적으로 지원합니다. 사이트에서 이를 사용 중이라면 [Disqus 댓글 제거하기](#pelican-remove-disqus)를 참조하세요.

이 가이드의 방법은 Pelican의 `THEME_TEMPLATES_OVERRIDES` 설정을 사용하여 프로젝트 내 폴더에서 테마의 아티클 템플릿을 확장합니다. 설치된 테마는 수정되지 않으므로 테마가 업데이트되어도 변경 사항이 유지됩니다.

이 가이드에는 FastComments 계정이 필요합니다. [여기에서 계정을 만들 수 있습니다.](https://fastcomments.com/auth/tenant-signup?packageId=flex)