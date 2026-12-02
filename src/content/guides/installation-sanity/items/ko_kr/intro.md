이 가이드는 Sanity로 콘텐츠가 관리되는 사이트에 FastComments 실시간 댓글 위젯을 추가하는 방법을 설명합니다. Sanity는 콘텐츠를 저장하고 API를 통해 제공하지만 공개 사이트를 렌더링하지는 않으므로, 위젯은 Sanity 문서를 렌더링하는 프론트엔드 애플리케이션에 추가됩니다. 각 댓글 스레드는 문서의 `_id`로 식별되므로, slug나 URL이 변경되어도 스레드는 해당 문서에 계속 연결됩니다.

Sanity는 사이트 방문자를 위한 댓글 기능을 제공하지 않습니다. Sanity Studio에는 Growth 플랜에서 사용할 수 있는 Comments 기능이 포함되어 있어, Studio 사용자가 콘텐츠를 편집하는 동안 필드와 텍스트에 댓글을 달 수 있습니다. 이러한 댓글은 콘텐츠 팀을 위한 것이며 공개 사이트에는 표시되지 않습니다.

이 튜토리얼에는 FastComments 계정이 필요합니다. [여기서 계정을 만들 수 있습니다.](https://fastcomments.com/auth/tenant-signup?packageId=flex)