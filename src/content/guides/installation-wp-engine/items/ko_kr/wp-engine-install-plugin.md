WordPress 관리자 화면에서 `Plugins > Add Plugin`으로 이동하여 `FastComments`를 검색한 후 `Install Now`를 클릭하고 `Activate`를 클릭합니다. 플러그인은 [wordpress.org](https://wordpress.org/plugins/fastcomments/)에서 다운로드하여 `Plugins > Add Plugin > Upload Plugin`으로 업로드할 수도 있습니다.

활성화한 후 관리자 메뉴에서 `FastComments`를 클릭합니다. 설정 과정에서는 계정이 EU에 있는지 여부를 묻고, 사이트를 FastComments 계정에 연결하며, 사이트의 기존 WordPress 댓글을 업로드할 수 있습니다. 업로드가 완료될 때까지 설정 페이지를 열어 두세요. 각 설정 단계와 검토, 알림, SSO에 대해서는 [WordPress 가이드](/guide-installation-wordpress.html)에 설명되어 있습니다.

#### WP Engine 플러그인 정책

FastComments는 WP Engine의 [금지 플러그인 목록](https://wpengine.com/support/disallowed-plugins/)에 없습니다. WP Engine은 이 목록이 금지 플러그인에 대한 유일한 공식 기준이라고 명시하고 있습니다.

#### 네트워크 요구 사항

플러그인과 FastComments 간의 모든 통신은 WordPress 서버에서 `fastcomments.com`(EU 계정의 경우 `eu.fastcomments.com`)으로 나가는 HTTPS 요청입니다. 댓글은 WordPress 서버가 FastComments를 폴링하여 WordPress로 다시 동기화되므로, FastComments가 사이트로 인바운드 연결을 여는 일은 없습니다.

플러그인의 설정 페이지는 사이트의 `/wp-json/fastcomments/v1/api/` 아래 관리자 전용 REST API 라우트를 호출하며, `/index.php?rest_route=/fastcomments/v1/api/...` 형태로 요청됩니다. 이 라우트는 로그인한 관리자의 요청만 허용합니다.