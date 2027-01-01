이 가이드는 WordPress VIP에서 호스팅되는 사이트에 FastComments WordPress 플러그인을 설치하는 방법을 다룹니다: 애플리케이션의 GitHub 저장소에 플러그인을 추가하고, 활성화하며, 사이트를 FastComments에 연결하는 과정입니다. 마지막 섹션에서는 플러그인에 영향을 주는 WordPress VIP 플랫폼의 요소들을 다룹니다: 비프로덕션 환경과 데이터 동기화, 페이지 캐시, 그리고 Cron Control입니다.

WordPress VIP 사이트의 댓글은 WordPress 댓글 시스템 또는 설치된 댓글 플러그인에 의해 처리됩니다. FastComments 플러그인은 테마의 댓글 섹션을 FastComments 위젯으로 대체합니다. 검토, 알림, SSO는 모든 WordPress 사이트와 동일한 방식으로 작동하며 [WordPress 가이드](/guide-installation-wordpress.html)에 문서화되어 있습니다.

WordPress VIP는 사전 승인된 서드파티 플러그인 목록을 유지 관리하지 않습니다. 해당 문서에서는 애플리케이션에 플러그인을 추가하기 전에 평가하는 방법을 설명합니다([Third-party plugins](https://docs.wpvip.com/plugins/third-party-plugins/)).

이 가이드에는 FastComments 계정이 필요합니다. [여기서 계정을 만들 수 있습니다.](https://fastcomments.com/auth/tenant-signup?packageId=flex)