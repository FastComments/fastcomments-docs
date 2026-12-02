코드는 Dev 환경에서 추가되며 Test와 Live로 배포됩니다. 각 환경은 자체 데이터베이스를 가지고 있으므로, 플러그인 또는 모듈을 각 환경에서 활성화하고 구성해야 합니다.

#### WordPress

1. Dev 환경을 SFTP 연결 모드로 설정하고, Dev 사이트의 WordPress 대시보드에서 `Plugins > Add New`를 통해 FastComments 플러그인을 설치한 후, Pantheon Site Dashboard에서 변경 사항을 커밋합니다.
2. 코드를 Test와 Live로 배포하고, Live에서 플러그인을 활성화합니다.
3. Live에서 FastComments 설정을 실행합니다.
4. 선택 사항으로, 플러그인의 `Advanced Settings`에서 `Sync Interval`을 `Every hour`로 선택합니다. Pantheon Cron은 한 시간에 한 번 WP-Cron을 실행합니다.

#### Drupal

1. 사이트 저장소의 로컬 클론에서 `composer require drupal/fcom`을 실행하고, `composer.json`과 `composer.lock`을 커밋한 후 Dev로 푸시합니다.
2. `terminus drush <site>.dev -- en fastcomments -y` 명령으로 모듈을 활성화하고, `/admin/config/content/fastcomments`에서 구성합니다.
3. 코드를 Test와 Live로 배포한 후, 각 환경에서 모듈을 활성화하고 구성합니다.

#### 공통

[domain configuration page](https://fastcomments.com/auth/my-account/configure-domains)에서 사이트의 커스텀 도메인과 사용 중인 `pantheonsite.io` 도메인을 추가합니다. Global CDN 설정은 변경할 필요가 없습니다.