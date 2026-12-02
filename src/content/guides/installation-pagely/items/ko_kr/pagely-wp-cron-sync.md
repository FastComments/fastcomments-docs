이 플러그인은 WP-Cron 이벤트인 `fastcomments_cron_hook`를 통해 FastComments의 새 댓글, 수정, 삭제를 WordPress 데이터베이스로 복사합니다. 간격은 FastComments 플러그인 페이지의 `Advanced Settings` 아래 `Sync Interval`에서 설정합니다: 24시간마다(기본값), 매시간, 15분마다, 또는 5분마다. 대규모 초기 댓글 가져오기도 일회성 WP-Cron 이벤트를 통해 백그라운드에서 계속 진행됩니다.

#### Pagely에서 WP-Cron이 실행되는 방식

Pagely에서는 페이지 로드 시 WP-Cron이 실행되지 않습니다. VPS 플랜에서는 서버 수준의 cron이 기본적으로 3분마다 WordPress 예약 작업을 실행하며, 간격은 조정할 수 있습니다([Does Pagely Have Any Cron Mechanisms](https://support.pagely.com/hc/en-us/articles/25607838359707-Does-Pagely-Have-Any-Cron-Mechanisms)). FastComments 동기화는 페이지가 캐시에서 제공되는지 여부와 관계없이 예정된 시간에, 최대 약 3분까지 지연되어 실행됩니다. 설정 변경은 필요하지 않습니다.

WordPress 대시보드에 `DISABLE_WP_CRON`이 true로 설정되어 있고 예약 작업이 실행되지 않는다는 알림이 표시될 수 있습니다. Pagely는 이 알림을 예상된 동작으로 문서화하고 있습니다: 예약 작업은 대신 서버 cron에 의해 실행됩니다([WordPress Cron Disabled Warnings](https://support.pagely.com/hc/en-us/articles/4404438680603-WordPress-Cron-Disabled-Warnings)).

#### 동기화 이벤트 확인

SSH를 통해 WP-CLI로 동기화 이벤트와 다음 실행 시간을 확인하거나, 즉시 실행할 수 있습니다:

[inline-code-attrs-start title = 'FastComments 동기화 이벤트 확인'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event list --hook=fastcomments_cron_hook
wp cron event run fastcomments_cron_hook
[inline-code-end]

FastComments 플러그인 페이지에서 `Manually Sync`를 사용하여 동기화를 시작할 수도 있습니다.