이 가이드는 콘텐츠가 Strapi에서 관리되는 사이트에 FastComments 실시간 댓글 위젯을 추가하는 방법을 설명합니다. Strapi는 헤드리스 CMS이며 페이지를 렌더링하지 않으므로, 위젯은 Strapi 항목을 렌더링하는 프론트엔드 애플리케이션에 추가됩니다. 각 댓글 스레드는 항목의 `documentId`로 식별되므로, 슬러그나 URL이 변경되어도 스레드는 해당 항목에 계속 연결됩니다.

Strapi에는 사이트 방문자를 위한 댓글 시스템이 포함되어 있지 않습니다. Strapi Marketplace에는 이를 위한 서드파티 플러그인이 등록되어 있습니다. 예를 들어 Comments(`strapi-plugin-comments`, Sensinum에서 유지 관리)는 댓글을 콘텐츠 타입으로 Strapi 데이터베이스에 저장합니다. FastComments는 댓글을 FastComments 서버에 저장하며 Strapi 플러그인이 필요하지 않습니다.

이 튜토리얼에는 FastComments 계정이 필요합니다. [여기에서 계정을 만들 수 있습니다.](https://fastcomments.com/auth/tenant-signup?packageId=flex)