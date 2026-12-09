위젯은 FastComments 서버로 요청을 보내기 때문에, 댓글 활동은 Pagely 사이트의 트래픽 통계나 접속 로그에 나타나지 않습니다. 대신 FastComments 계정에 기록됩니다.

#### 댓글 활동 측정하기

[Analytics 페이지](https://fastcomments.com/auth/my-account/analytics)에서는 계정에 대해 다음 항목들이 보고됩니다:

- `Users Online`: 현재 위젯이 포함된 페이지를 보고 있는 방문자 수. 이 값은 실시간입니다.
- `Top Pages`: 댓글이 가장 많은 페이지들. `Sort by users online`을 선택하면 목록이 현재 방문자 수 기준으로 정렬됩니다.
- `Page Loads`: 위젯이 포함된 페이지가 열린 횟수, 일별 기준.
- `Comments Left`: 게시된 모든 댓글 수, 일별 기준. 승인되지 않은 댓글과 스팸 댓글도 포함됩니다.
- `Votes Left`: 댓글에 대한 투표 수, 일별 기준.
- `Accounts Created`: 사이트에 처음으로 댓글을 단 방문자와 새 SSO 사용자 수, 일별 기준.

일별 지표는 최대 1분까지 지연될 수 있습니다. [Site Analytics](/guide-analytics.html#analytics-site)를 참고하세요.

`Comments Left`를 `Page Loads`와 비교하면 게시물 조회수 중 댓글로 이어지는 비율을 알 수 있습니다.

관리자와 중재자에게 발송되는 요약 이메일에도 해당 기간의 새 댓글 수, 승인된 댓글 수, 스팸 댓글 수, 새 사용자 수가 포함됩니다.

#### 사이트에 활동 표시하기

플러그인은 게시물 목록에서 각 게시물 옆에 표시되는 WordPress 댓글 수를 FastComments의 댓글 수로 대체합니다. 댓글 수는 페이지가 로드된 후 페이지당 한 번의 요청으로 로드되므로, 캐시된 아카이브 페이지에서도 최신 댓글 수가 표시됩니다.

세 가지 위젯이 사이트 전체의 활동을 표시합니다. 각 위젯은 숏코드로도, `Appearance > Widgets` 아래의 위젯으로도 사용할 수 있습니다:

- `[fastcomments_recent_comments]`: 가장 최근의 댓글들을 표시합니다. [Recent Comments Widget](/guide-installation-wordpress.html#wordpress-recent-comments-widget)을 참고하세요.
- `[fastcomments_recent_discussions]`: 가장 최근에 댓글 활동이 있었던 게시물들을 표시합니다. [Recent Discussions Widget](/guide-installation-wordpress.html#wordpress-recent-discussions-widget)을 참고하세요.
- `[fastcomments_top_pages]`: 댓글이 가장 많은 게시물들을 표시합니다. [Top Pages Widget](/guide-installation-wordpress.html#wordpress-top-pages-widget)을 참고하세요.

이 위젯들은 브라우저에서 콘텐츠를 로드하므로, Pagely 페이지 캐시에서 제공되는 페이지에서도 최신 데이터를 표시합니다.

#### 댓글 작성자 다시 불러오기

FastComments는 누군가 댓글 작성자의 댓글에 답글을 달거나 댓글 작성자를 멘션할 때 이메일로 알려줍니다. 댓글 작성자는 게시물을 구독하여 새 댓글을 즉시, 시간별 요약, 또는 일별 요약으로 받아볼 수도 있습니다. 로그인한 댓글 작성자는 위젯의 벨 아이콘 아래에서 알림을 볼 수 있습니다. [Notifications](/guide-notifications.html)를 참고하세요.

알림 이메일은 FastComments에서 발송되며 WordPress 사이트의 이메일 설정을 사용하지 않습니다.

게시물을 열어둔 방문자에게는 새 댓글, 투표, 답글이 페이지를 새로고침하지 않고도 실시간으로 표시됩니다.

#### 댓글 작성 절차 줄이기

플러그인의 SSO 옵션이 활성화되면 WordPress에 로그인한 방문자는 WordPress 계정으로 댓글을 달 수 있으며 별도의 계정을 만들 필요가 없습니다. SSO는 FastComments 플러그인 페이지의 `SSO Settings`에서 활성화할 수 있습니다. [Membership-Only Sites (SSO)](/guide-installation-wordpress.html#wordpress-membership-sites)와 이 가이드의 Page Cache 섹션에 있는 로그인 사용자 관련 참고 사항을 참고하세요.

#### 설문조사(Polls)

위젯 사용자 지정 설정에서 `Enable Polls`를 켜면 댓글 툴바에 설문조사 버튼이 추가됩니다. 결과는 게시물을 보고 있는 모든 사용자에게 실시간으로 업데이트됩니다. [Polls 문서](/guide-polls.html)를 참고하세요.