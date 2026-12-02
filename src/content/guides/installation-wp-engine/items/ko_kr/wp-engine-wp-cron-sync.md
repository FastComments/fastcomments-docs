이 플러그인은 WP-Cron 이벤트인 `fastcomments_cron_hook`을 통해 FastComments의 새 댓글, 수정, 삭제 내용을 WordPress 데이터베이스로 복사합니다. 간격은 FastComments 플러그인 페이지의 `Advanced Settings` 아래 `Sync Interval`에서 설정합니다: 24시간마다(기본값), 매시간, 15분마다, 또는 5분마다. 대규모 초기 댓글 가져오기도 일회성 WP-Cron 이벤트를 통해 백그라운드에서 계속 진행됩니다.

#### 기본 WP-Cron 동작

기본적으로 WP-Cron은 페이지가 로드될 때 예정된 이벤트를 확인하므로, 이벤트는 사이트에 트래픽이 있을 때만 실행됩니다. WP Engine은 낮은 트래픽을 이벤트가 예정된 시간에 실행되지 못하는 가장 흔한 원인으로 설명합니다([Event Scheduling and wp-cron](https://wpengine.com/support/wp-cron-wordpress-scheduling/)). 페이지 캐시에서 제공되는 페이지 뷰는 PHP에서 처리되지 않아 WP-Cron을 트리거하지 않으므로, 대부분의 익명 트래픽이 캐시되는 사이트에서는 FastComments 동기화가 선택한 간격보다 늦게 실행될 수 있습니다.

#### Alternate Cron 활성화

WP Engine의 Alternate Cron은 서버에서 매분 `wp-cron.php`를 요청하여 예정된 이벤트를 실행하는 서비스입니다. 플러그인이 활성화된 각 환경에서 이를 활성화하세요:

1. WP Engine User Portal에서 `Sites` 페이지로 이동하여 환경을 선택합니다.
2. 왼쪽 메뉴에서 `Utilities`를 클릭합니다. `Advanced` 드롭다운을 펼쳐야 할 수도 있습니다.
3. `Alternate cron` 토글을 켭니다.

Alternate Cron은 환경의 `wp-config.php`에 `define( 'DISABLE_WP_CRON', true );`를 설정합니다. 해당 줄을 수동으로 추가하는 것만으로는 Alternate Cron이 활성화되지 않습니다.

Alternate Cron은 WP Engine의 비밀번호 보호와 함께 작동합니다. 기본 인증과 같은 다른 방법으로 보호되는 환경에서는 작동하지 않는데, 이는 `wp-cron.php`가 공개적으로 접근 가능해야 하기 때문입니다. WP-Cron 역시 기본 인증 뒤에 있는 사이트에서는 작동하지 않습니다.

#### 동기화 이벤트 확인

SSH를 통해 WP-CLI로 동기화 이벤트와 다음 실행 시간을 확인하거나, 즉시 실행할 수 있습니다:

[inline-code-attrs-start title = 'FastComments 동기화 이벤트 확인'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event list --hook=fastcomments_cron_hook
wp cron event run fastcomments_cron_hook
[inline-code-end]

FastComments 플러그인 페이지에서 `Manually Sync`를 사용하여 동기화를 시작할 수도 있습니다.