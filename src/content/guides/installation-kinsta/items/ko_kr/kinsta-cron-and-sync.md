이 플러그인은 WP-Cron 이벤트인 `fastcomments_cron_hook`을 사용하여 FastComments의 댓글을 WordPress 데이터베이스로 다시 복사합니다. 이 복사본은 백업용 및 WordPress 댓글을 읽는 플러그인을 위해 유지됩니다. 댓글은 방문자에게 FastComments에서 표시되므로, 동기화 일정이 방문자가 보는 내용에는 영향을 주지 않습니다.

#### 동기화 간격

플러그인의 `Advanced Settings` 페이지에서 `Sync Interval` 설정으로 동기화 실행 빈도를 선택할 수 있습니다:

- 24시간마다 (기본값)
- 매시간
- 15분마다
- 5분마다

#### Kinsta에서 WP-Cron 실행 방식

Kinsta는 WP-Cron을 실행하는 모든 사이트에 대해 15분마다 서버 크론 작업을 실행합니다 ([Kinsta: How to Disable WP-Cron](https://kinsta.com/blog/disable-wp-cron/)). WordPress는 또한 `wp-config.php`에서 `DISABLE_WP_CRON`이 `true`로 설정되어 있지 않은 한, WordPress에 도달하는 페이지 요청 중에 WP-Cron을 실행합니다. Kinsta의 페이지 캐시에서 제공되는 페이지는 WordPress에 도달하지 않습니다.

서버 크론이 있으면 일별, 시간별, 15분 간격은 추가 설정 없이도 일정대로 실행됩니다. 5분 간격은 WP-Cron이 실행되는 빈도로만 실행됩니다. Kinsta 지원팀은 사이트의 서버 크론 간격을 낮출 수 있으며, Kinsta에서 허용하는 서버 크론 작업의 최소 간격은 5분입니다 ([Kinsta Docs: Cron Jobs](https://kinsta.com/docs/wordpress-hosting/site-management/cron-jobs/)).

#### 초기 댓글 업로드

설정 과정에서 플러그인은 설정 페이지가 열려 있는 동안 기존 WordPress 댓글을 FastComments로 업로드합니다. 업로드가 완료되기 전에 설정 페이지가 닫히면, 업로드는 일회성 WP-Cron 이벤트를 통해 계속 진행되므로 WP-Cron이 실행될 때마다 진행됩니다: Kinsta의 서버 크론에 의해 15분마다, 또는 WordPress에 도달하는 요청 시 더 빨리 진행됩니다. 업로드가 완료될 때까지 설정 페이지를 열어 두세요.

#### 수동으로 동기화 실행

[WordPress 가이드](/guide-installation-wordpress.html)에 설명된 대로 플러그인 대시보드에서 `Manually Sync`를 사용하여 언제든지 동기화를 시작할 수 있습니다. SSH를 통해 WP-CLI로 이벤트를 직접 실행할 수 있습니다:

[inline-code-attrs-start title = 'WP-CLI로 FastComments 동기화 실행'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event run fastcomments_cron_hook
[inline-code-end]