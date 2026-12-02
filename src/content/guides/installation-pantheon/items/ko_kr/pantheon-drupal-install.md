FastComments 모듈은 [drupal.org/project/fcom](https://www.drupal.org/project/fcom)에 게시되어 있습니다. Drupal 10 및 11을 지원하며 PHP 8.1 이상이 필요합니다. Composer 패키지 이름은 `drupal/fcom`이고 모듈의 머신 이름은 `fastcomments`입니다. 코어의 `user` 및 `field` 모듈에만 의존합니다.

#### Integrated Composer로 모듈 추가하기

Pantheon의 `drupal-composer-managed` 업스트림을 사용하는 Drupal 사이트는 Integrated Composer를 사용합니다. Pantheon은 커밋된 `composer.lock`을 사용하여 코드가 푸시될 때 `composer install`을 실행하므로 `composer.json`과 `composer.lock`만 커밋됩니다. Drupal 관리자 인터페이스에서 모듈을 설치하면 `composer.json`이 업데이트되지 않으며, 그렇게 추가된 모듈은 다음 빌드에서 제거됩니다.

1. Pantheon 사이트 대시보드에서 `Dev` 탭을 열고 `Code`를 선택한 다음 연결 모드를 `Git`으로 설정합니다.
2. `Clone with Git`을 클릭하고 터미널에서 클론 명령을 실행합니다.
3. 클론한 저장소에서 모듈을 추가하고 변경 사항을 푸시합니다:

[inline-code-attrs-start title = 'FastComments 모듈 추가하기'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
composer install
composer require drupal/fcom
git add composer.json composer.lock
git commit -m "Add FastComments module"
git push origin master
[inline-code-end]

Dev 환경은 `master` 브랜치를 추적합니다. Pantheon이 Composer를 실행하고 변경 사항을 Dev에 배포합니다.

#### Dev에서 활성화 및 구성하기

Terminus를 사용하거나 Dev 사이트의 `Extend`(`/admin/modules`)에서 모듈을 활성화합니다:

[inline-code-attrs-start title = 'Dev에서 모듈 활성화하기'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus drush <site>.dev -- en fastcomments -y
[inline-code-end]

`Administration > Configuration > Content > FastComments`(`/admin/config/content/fastcomments`)에서 Tenant ID, API Secret, SSO 모드를 구성하고, 콘텐츠 타입에 `FastComments` 필드를 추가합니다. 이 단계들과 데이터베이스 외부에 API Secret을 저장하는 옵션은 [Drupal 가이드](/guide-installation-drupal.html)에 설명되어 있습니다.

#### Test 및 Live로 배포하기

1. `Test` 탭을 열고 `Deploys`를 선택한 다음 `Deploy Code from Development to Test Environment`를 클릭합니다.
2. `Live` 탭을 열고 `Deploys`를 선택한 다음 `Deploy Code from Test to Live Environment`를 클릭합니다.

배포는 코드만 이동합니다. 모듈 상태와 모듈 구성은 각 환경의 데이터베이스에 저장됩니다. Test와 Live에서 모듈을 활성화하고 구성하거나, 구성 관리 워크플로우를 통해 구성을 배포합니다:

[inline-code-attrs-start title = 'Live에서 모듈 활성화하기'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus env:deploy <site>.test
terminus env:deploy <site>.live
terminus drush <site>.live -- en fastcomments -y
[inline-code-end]

#### Cron

이 모듈은 Drupal cron을 사용하지 않으므로 Pantheon의 시간별 cron의 영향을 받지 않습니다. 위젯은 페이지가 조회될 때 브라우저에서 FastComments로부터 댓글을 로드합니다.

#### Webhook URL

모듈의 설정 페이지에는 댓글 알림 이메일을 위해 [FastComments 웹훅 페이지](https://fastcomments.com/auth/my-account/manage-data/webhooks)에서 구성할 웹훅 URL(`/fastcomments/webhook`)이 표시됩니다. 이 URL은 설정 페이지가 열린 환경의 도메인을 기반으로 생성됩니다. 사이트의 커스텀 도메인으로 Live에서 설정 페이지를 열어 웹훅이 `pantheonsite.io` 도메인이 아닌 Live를 가리키도록 하세요.