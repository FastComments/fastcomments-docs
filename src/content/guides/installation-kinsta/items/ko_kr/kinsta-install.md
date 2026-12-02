Kinsta 사이트는 표준 WordPress 플러그인 설치 프로그램을 사용합니다. MyKinsta는 이미 설치된 플러그인을 업데이트, 활성화 및 비활성화할 수 있지만, 새 플러그인은 WordPress에서 설치합니다.

#### WordPress에서 설치

1. 사이트의 WordPress 대시보드에 로그인합니다.
2. `Plugins > Add New`로 이동하여 `FastComments`를 검색합니다.
3. `Install Now`를 클릭한 다음 `Activate`를 클릭합니다.

플러그인은 [wordpress.org/plugins/fastcomments](https://wordpress.org/plugins/fastcomments/)에서 다운로드하여 `Plugins > Add New > Upload Plugin`으로 업로드할 수도 있습니다.

FastComments는 Kinsta의 [금지 및 비호환 플러그인 목록](https://kinsta.com/docs/wordpress-hosting/wordpress-plugins-themes/wordpress-banned-incompatible-plugins/)에 없으므로 Kinsta는 설치를 차단하지 않습니다.

#### 설정 실행

WordPress 왼쪽 탐색 메뉴에서 `FastComments`를 클릭하고 설정 단계를 따릅니다. 설정은 FastComments 계정을 생성하거나 연결하며, 계정이 EU에서 호스팅되는지 묻고 기존 WordPress 댓글을 업로드할 수 있습니다. 단계는 [WordPress 가이드](/guide-installation-wordpress.html)에 설명되어 있습니다.

사이트의 현재 댓글이 있는 라이브 환경에서 설정을 실행하십시오. Kinsta 스테이징 환경에서 테스트하기 전에 `Staging Environments and Domains`를 참조하십시오.

#### 네트워크 요구 사항

플러그인이 수행하는 모든 요청은 Kinsta 서버에서 `fastcomments.com`으로, EU 계정의 경우 `eu.fastcomments.com`으로 나가는 HTTPS 요청입니다. `/wp-json/fastcomments/v1/api/` 아래의 플러그인 REST 경로는 플러그인의 관리자 페이지에서 사용되며 관리자 권한이 필요합니다. 인바운드 방화벽 규칙이나 Kinsta 구성 변경은 필요하지 않습니다.