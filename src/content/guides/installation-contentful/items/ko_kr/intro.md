이 가이드는 콘텐츠가 Contentful에 저장된 웹사이트 또는 앱에 FastComments 실시간 댓글 위젯을 추가하는 방법을 설명합니다.

Contentful은 헤드리스 CMS이며 페이지를 렌더링하지 않습니다. 위젯은 Content Delivery API에서 엔트리를 가져와 렌더링하는 프론트엔드에 추가되며, 각 댓글 스레드는 슬러그나 URL이 아닌 엔트리의 ID에 연결됩니다. 엔트리 편집기의 Comments 탭에 있는 Contentful 자체 댓글은 편집 중에 스페이스 멤버가 엔트리에 대해 논의하기 위한 것으로, 사이트 방문자에게는 표시되지 않습니다.

이 튜토리얼에는 FastComments 계정이 필요합니다. [여기에서 계정을 만들 수 있습니다.](https://fastcomments.com/auth/tenant-signup?packageId=flex)