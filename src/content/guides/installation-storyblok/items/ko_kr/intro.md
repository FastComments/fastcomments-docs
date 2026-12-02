이 가이드는 콘텐츠가 Storyblok에 저장된 웹사이트나 앱에 FastComments 실시간 댓글 위젯을 추가하는 방법을 설명합니다.

Storyblok은 헤드리스 CMS이며 퍼블릭 사이트를 렌더링하지 않습니다. 위젯은 Content Delivery API에서 스토리를 가져와 렌더링하는 프론트엔드에 추가되며, 각 댓글 스레드는 슬러그나 URL이 아닌 스토리의 UUID에 연결됩니다. Visual Editor에서 각 필드의 댓글 버튼을 통해 열리는 Storyblok 자체 댓글은 스페이스 멤버들 간의 스토리 콘텐츠에 대한 논의입니다. 이는 사이트 방문자에게 표시되지 않습니다.

이 튜토리얼에는 FastComments 계정이 필요합니다. [여기에서 계정을 만들 수 있습니다.](https://fastcomments.com/auth/tenant-signup?packageId=flex)