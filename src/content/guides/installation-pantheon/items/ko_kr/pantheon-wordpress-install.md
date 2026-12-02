Pantheon에서는 코드를 Dev 환경(및 Multidev 환경)에서만 추가하거나 변경할 수 있습니다. Test와 Live는 배포를 통해 코드를 받으며, 코드는 읽기 전용입니다. WordPress 대시보드에서 플러그인을 설치하는 것은 SFTP 연결 모드의 Dev에서만 작동합니다. WordPress가 FTP 자격 증명을 요구한다면 환경 또는 연결 모드가 잘못된 것입니다.

#### Dev에 설치

1. Pantheon 사이트 대시보드에서 `Dev` 탭을 열고, `Code`를 선택한 다음, 연결 모드를 `SFTP`로 설정합니다.
2. `Site Admin`을 클릭하여 Dev의 WordPress 대시보드를 엽니다.
3. `Plugins > Add New`로 이동하여 `FastComments`를 검색하고 `Install Now`를 클릭합니다.
4. 사이트 대시보드로 돌아가 대기 중인 변경 사항을 검토하고, 커밋 메시지를 입력한 후 `Commit`을 클릭합니다.

이 플러그인은 [wordpress.org/plugins/fastcomments](https://wordpress.org/plugins/fastcomments/)에서도 이용할 수 있습니다. Pantheon의 `wordpress-composer-managed` 업스트림 기반 사이트는 대신 Composer로 플러그인을 추가하며, 사이트의 `composer.json`에 설정된 WordPress.org 미러(WPackagist 또는 WP Packages)를 사용합니다.

#### Test 및 Live로 배포

1. `Test` 탭을 열고, `Deploys`를 선택한 다음, `Deploy Code from Development to Test Environment`를 클릭합니다.
2. `Live` 탭을 열고, `Deploys`를 선택한 다음, `Deploy Code from Test to Live Environment`를 클릭합니다.

플러그인 활성화는 데이터베이스에 저장되며, 각 환경은 자체 데이터베이스를 가지고 있습니다. FastComments를 사용하려는 각 환경에서 해당 환경의 WordPress 대시보드의 `Plugins`에서 플러그인을 활성화하세요.

Terminus로 동일한 단계를 수행하는 방법:

[inline-code-attrs-start title = 'Terminus로 설치 및 배포'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus connection:set <site>.dev sftp
terminus wp <site>.dev -- plugin install fastcomments
terminus env:commit <site>.dev --message="Install FastComments"
terminus env:deploy <site>.test
terminus env:deploy <site>.live
terminus wp <site>.live -- plugin activate fastcomments
[inline-code-end]

#### Live에서 설정 실행

Live 사이트의 WordPress 왼쪽 탐색에서 `FastComments`를 클릭하고 설정 단계를 따르세요. Live 데이터베이스에는 사이트의 현재 댓글이 저장되어 있으므로, 이를 FastComments로 업로드하려면 해당 환경에서 설정을 실행하세요. 설정 방법은 [WordPress 가이드](/guide-installation-wordpress.html)에 설명되어 있습니다.

#### 네트워크 요구 사항

플러그인이 수행하는 모든 요청은 Pantheon에서 `fastcomments.com`(EU 계정의 경우 `eu.fastcomments.com`)으로 나가는 HTTPS 요청입니다. `/wp-json/fastcomments/v1/api/` 아래의 플러그인 REST 라우트는 플러그인의 관리자 페이지에서 사용되며 관리자 권한이 필요합니다.