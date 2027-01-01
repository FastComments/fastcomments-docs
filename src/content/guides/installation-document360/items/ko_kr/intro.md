이 가이드는 Document360 지식 기반 사이트의 문서에 FastComments 실시간 댓글 위젯을 사이트의 사용자 지정 JavaScript 설정을 사용하여 추가하는 방법을 설명합니다.

Document360 지식 기반 사이트는 단일 페이지 애플리케이션입니다. 독자가 다른 문서를 열면 문서 내용만 교체되고 페이지는 다시 로드되지 않습니다. 이 가이드의 코드는 Document360의 `articleload` 이벤트에서 실행되므로 각 문서는 자체 댓글 스레드를 표시합니다.

사용자 지정 JavaScript를 추가하려면 지식 기반 포털에 대한 관리자 수준 권한이 있는 사용자 계정이 필요합니다.

Document360에는 Disqus 및 Commento 댓글 시스템을 위한 기본 통합 기능이 있습니다. 이 중 하나가 활성화되어 있다면 [1단계](#document360-turn-off-existing-comments)에서 설명하는 대로 비활성화하세요.

이 가이드에는 FastComments 계정이 필요합니다. [여기에서 계정을 만들 수 있습니다.](https://fastcomments.com/auth/tenant-signup?packageId=flex)