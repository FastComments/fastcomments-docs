댓글은 WordPress 관리자 화면의 `Comments` 화면이 아닌 FastComments의 [Moderate Comments](https://fastcomments.com/auth/my-account/moderate-comments) 페이지에서 검토됩니다. WordPress 관리자 화면의 FastComments 플러그인 페이지에서 이 페이지로 연결됩니다. 전체 참조 문서는 [Moderation guide](/guide-moderation.html)입니다.

#### 검토 범위 선택하기

검토가 필요한 댓글 수는 [Comment Moderation Settings](https://fastcomments.com/auth/my-account/moderate-comments/settings) 페이지의 승인 설정에 따라 달라집니다:

- `Automatically Approve Comments`는 스팸으로 감지되지 않는 한 댓글이 게시되는 즉시 표시합니다. 이 설정이 꺼져 있으면 모든 댓글은 검토자가 승인할 때까지 숨겨집니다.
- `Only Auto Approve For Approved Users`는 댓글 작성자의 첫 댓글에 대해서만 승인을 요구합니다. 댓글 중 하나가 승인되면 이후 댓글은 검토 없이 표시됩니다.
- `Only Auto Approve Verified Comments`는 이메일 주소를 인증하지 않은 댓글 작성자의 댓글에 대해서만 승인을 요구합니다.
- `Automatically Un-Approve Flagged Comments`는 설정한 수의 독자가 댓글을 신고하면 해당 댓글을 숨겨서, 검토자가 보기 전에 독자가 댓글을 제거할 수 있도록 합니다.

이 설정들은 [How Approvals Work](/guide-moderation.html#moderation-approvals) 및 [Flagging](/guide-moderation.html#flagging)에 설명되어 있습니다.

#### 대기열 처리하기

- 일괄 작업으로 선택한 모든 댓글을 승인, 삭제, 스팸 표시 또는 검토 완료 표시할 수 있습니다. `Select All`은 현재 페이지의 댓글뿐만 아니라 현재 필터와 일치하는 모든 댓글로 확장할 수 있습니다. [Bulk Actions](/guide-moderation.html#bulk-actions)를 참조하세요.
- 댓글 작성자는 이메일 주소 또는 IP 주소로, 영구적으로 또는 섀도우 밴(shadow ban) 방식으로 해당 작성자의 어떤 댓글에서든 차단될 수 있습니다. [Banning Users](/guide-moderation.html#banning-users)를 참조하세요.
- 검토 페이지에는 [키보드 단축키](/guide-moderation.html#keyboard-shortcuts), [필터](/guide-moderation.html#filters), [검색](/guide-moderation.html#search) 기능이 있습니다.
- 욕설은 편집 가능한 단어 블랙리스트를 사용하여 자동으로 가려집니다. [Masking Profanity](/guide-moderation.html#profanity-mask)를 참조하세요.

검토 작업은 페이지가 열려 있는 방문자에게 즉시 적용됩니다. 댓글은 캐시된 HTML의 일부가 아니므로 Pagely 캐시 퍼지가 필요하지 않습니다.

#### 이메일로 검토하기

관리자와 검토자는 일별, 주별 또는 월별 요약 이메일을 받을 수 있습니다. 요약 이메일에는 검토가 필요한 최근 댓글 3개가 나열됩니다. 각 댓글에는 로그인 없이 승인, 스팸 표시 또는 답변을 위해 열 수 있는 링크가 있습니다. 빈도는 [Edit Notifications](https://fastcomments.com/auth/my-account/edit-notifications) 페이지에서 설정합니다. [Moderation Via Email](/guide-moderation.html#moderation-via-email)을 참조하세요.

이 이메일은 FastComments에서 발송되며 WordPress 사이트의 이메일 설정을 사용하지 않습니다.

#### 게시물에서 검토하기

로그인한 검토자는 게시물 자체의 댓글 스레드에서 댓글에 대해 작업할 수 있습니다: 고정, 편집, 삭제, 삭제 및 댓글 작성자 차단, 승인 또는 숨기기, 스팸 또는 스팸 아님 표시. 댓글 영역 상단 메뉴의 `Close Thread`는 해당 게시물에 대한 새 댓글을 중단시킵니다. [Moderation Actions From Comment Widget](/guide-moderation.html#comment-actions-from-comment-widget)을 참조하세요.

WordPress 편집기에서 `Allow comments`가 꺼진 게시물은 기존 댓글을 읽기 전용으로 표시합니다.

#### 작업 분담하기

- 검토자는 [Comment Moderators](https://fastcomments.com/auth/my-account/moderate-comments/moderators) 페이지에서 이름과 이메일 주소로 추가됩니다. Pagely 사이트의 WordPress 계정은 필요하지 않습니다. [Adding Moderators](/guide-moderation.html#moderators-adding)를 참조하세요.
- 플러그인의 SSO 옵션이 활성화되면 WordPress 사용자는 WordPress 계정으로 댓글 위젯에 로그인됩니다. WordPress 관리자를 [Users & Administrators](https://fastcomments.com/auth/my-account/users)에 추가하고, 검토자는 동일한 이메일 주소로 Comment Moderators에 추가하세요.
- 검토자 페이지에서는 각 검토자별로 승인, 검토, 삭제, 편집, 스팸 표시한 댓글 수와 차단한 사용자 수를 보여줍니다. [Moderator Stats](/guide-moderation.html#moderator-stats)를 참조하세요.
- [Moderation Groups](/guide-moderation.html#moderation-groups)는 검토자가 볼 수 있는 댓글을 제한합니다.

#### 자동 및 위탁 검토

[AI Agents](/guide-ai-agents.html)는 새 댓글이나 신고 임계값과 같은 이벤트에 대응하여 스팸 표시, 사용자 차단, 답변 작성을 할 수 있습니다. 각 에이전트는 드라이 런(dry run) 모드로 시작되며, 이 모드에서는 실제로 작업을 수행하지 않고 수행할 작업을 기록합니다.

[Human Moderation Services](/guide-moderation.html#human-moderation-services)는 귀하의 가이드라인에 따라 FastComments 검토자가 귀하의 대기열을 검토하는 서비스입니다.