이 플러그인은 WP-Cron 이벤트인 `fastcomments_cron_hook`을 통해 FastComments의 댓글을 WordPress 데이터베이스로 다시 복사합니다. 이 복사본은 백업 및 WordPress 댓글을 읽는 플러그인을 위해 유지됩니다. 댓글은 방문자에게 FastComments에서 표시되므로, 동기화 일정은 방문자가 보는 내용에 영향을 주지 않습니다.

#### 동기화 간격

플러그인의 `Advanced Settings` 페이지에서 `Sync Interval` 설정으로 동기화 실행 빈도를 선택할 수 있습니다:

- 24시간마다 (기본값)
- 매시간
- 15분마다
- 5분마다

#### Pantheon에서 WP-Cron이 실행되는 방식

Pantheon의 WordPress 업스트림은 페이지 요청 시 WP-Cron을 비활성화합니다. 대신 Pantheon Cron이 각 환경에서 `wp cron event run --due-now`를 한 시간에 한 번 실행합니다. 유휴 상태로 종료된 환경에서는 실행되지 않으며, cron 실행은 최대 180초까지 걸릴 수 있습니다 ([Pantheon 문서: WordPress용 Cron](https://docs.pantheon.io/guides/wordpress-developer/wordpress-cron)).

`Every 24 hours` 및 `Every hour` 간격은 Pantheon Cron에 따라 일정대로 실행됩니다. `Every 15 minutes` 및 `Every 5 minutes` 간격은 외부 서비스가 사이트의 cron을 호출하지 않는 한 최대 한 시간에 한 번만 실행됩니다. cron을 더 자주 실행하려면, Pantheon의 문서에서 `wp-config-pantheon.php`의 `require_once` 위에 있는 `wp-config.php`에서 WP-Cron을 비활성화하고 외부 cron 서비스에서(예: 15분마다) `https://example.com/wp-cron.php?doing_wp_cron`을 호출하는 방법을 설명합니다.

WordPress 멀티사이트에서는 Pantheon Cron이 기본적으로 비활성화되며, 표준 WP-Cron이 페이지 요청 시 실행됩니다.

#### 초기 댓글 업로드

설정 과정에서 플러그인은 설정 페이지가 열려 있는 동안 기존 WordPress 댓글을 FastComments로 업로드합니다. 업로드가 완료되기 전에 설정 페이지가 닫히면, 업로드는 일회성 WP-Cron 이벤트를 통해 계속되며, Pantheon에서는 이 이벤트가 Pantheon Cron에 의해 한 시간에 한 번 실행됩니다. 업로드가 완료될 때까지 설정 페이지를 열어 두세요.

#### 수동으로 동기화 실행

[WordPress 가이드](/guide-installation-wordpress.html)에 설명된 대로 플러그인 대시보드에서 `Manually Sync`를 통해 언제든지 동기화를 시작할 수 있습니다. Terminus를 사용하여 환경의 예정된 WP-Cron 이벤트를 실행하세요:

[inline-code-attrs-start title = 'Terminus로 예정된 Cron 이벤트 실행'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus wp <site>.live -- cron event run --due-now
[inline-code-end]