이 플러그인은 WP-Cron 이벤트인 `fastcomments_cron_hook`를 통해 FastComments의 새 댓글, 수정, 삭제 내용을 WordPress 데이터베이스로 복사합니다. 이 복사본은 백업 및 WordPress 댓글을 읽는 다른 플러그인을 위해 유지됩니다. 댓글은 방문자에게 FastComments에서 표시되므로, 동기화 일정은 방문자가 보는 내용에 영향을 주지 않습니다.

#### WordPress VIP에서 Cron 실행 방식

WordPress VIP는 Cron Control 플러그인으로 WP-Cron 이벤트를 실행합니다. 러너가 30초마다 예정된 이벤트를 확인하고, 웹 요청을 처리하는 컨테이너와 분리된 컨테이너에서 이를 실행합니다. 페이지 조회는 cron을 트리거하지 않으며, `wp-cron.php`는 비활성화되어 있습니다([WP-Cron](https://docs.wpvip.com/wordpress-on-vip/cron-control/)).

FastComments 동기화는 표준 WP-Cron 함수를 사용하며 별도의 Cron Control 설정이 필요하지 않습니다. 사이트 트래픽이나 페이지 캐싱과 관계없이 예정된 대로 실행됩니다.

#### 동기화 간격

간격은 FastComments 플러그인 페이지의 `Advanced Settings` 아래 `Sync Interval`에서 설정합니다:

- 24시간마다 (기본값)
- 매시간
- 15분마다
- 5분마다

WordPress VIP 문서에 따르면 15분보다 자주 실행되는 cron 이벤트는 [사이트 성능에 상당한 영향을 줄 수 있습니다](https://docs.wpvip.com/technical-references/code-review/vip-warnings/). 15분 이상의 간격을 사용하십시오.

#### 초기 댓글 업로드

기존 댓글을 업로드하는 중에 설정 페이지가 닫히면, 업로드는 `fastcomments_send_comments_continue_hook` 훅의 일회성 이벤트를 통해 계속됩니다. 각 이벤트는 약 15초 동안 댓글을 전송하고 다음 이벤트를 예약하며, 모든 댓글이 업로드될 때까지 반복합니다.

#### 동기화 이벤트 확인

VIP-CLI를 사용하여 동기화 이벤트와 다음 실행 시간을 확인하거나, 즉시 실행할 수 있습니다:

[inline-code-attrs-start title = 'FastComments 동기화 이벤트 확인'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
vip @<app>.<env> -- wp cron event list --hook=fastcomments_cron_hook
vip @<app>.<env> -- wp cron event run fastcomments_cron_hook
[inline-code-end]

멀티사이트 네트워크에서는 `--url=<site-url>`을 추가하여 사이트를 선택합니다.

FastComments 플러그인 페이지에서 `Manually Sync`로 동기화를 시작할 수도 있습니다. [환경 및 데이터 동기화](#wordpress-vip-environments)에 설명된 대로 FastComments가 일시 중지된 환경에서는 이 이벤트가 동기화 없이 종료됩니다.