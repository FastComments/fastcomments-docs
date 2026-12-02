WordPress 관리자 화면에서 `Plugins > Add Plugin`으로 이동하여 `FastComments`를 검색하고, `Install Now`를 클릭한 후 `Activate`를 클릭합니다. 플러그인은 [wordpress.org](https://wordpress.org/plugins/fastcomments/)에서 다운로드하여 `Plugins > Add Plugin > Upload Plugin`으로 업로드할 수도 있습니다.

활성화한 후 관리자 메뉴에서 `FastComments`를 클릭합니다. 설정 과정에서는 계정이 EU에 있는지 여부를 묻고, 사이트를 FastComments 계정에 연결하며, 사이트의 기존 WordPress 댓글을 업로드할 수 있습니다. 업로드가 완료될 때까지 설정 페이지를 열어 두세요. 각 설정 단계와 검토(moderation), 알림, SSO에 대해서는 [WordPress 가이드](/guide-installation-wordpress.html)에 자세히 설명되어 있습니다.

#### Pagely 플러그인 정책

FastComments는 Pagely의 [허용되지 않는 플러그인 목록](https://support.pagely.com/hc/en-us/articles/201255990-Which-Plugins-and-Themes-Are-Allowed)에 포함되어 있지 않습니다.

Pagely는 [WordPress 플러그인을 자동으로 업데이트](https://support.pagely.com/hc/en-us/articles/200237360-How-Does-Pagely-Handle-WordPress-Core-Plugin-Updates)하므로, FastComments 플러그인의 새 릴리스는 수동 업데이트 없이 설치됩니다.

#### 네트워크 요구 사항

플러그인과 FastComments 간의 모든 통신은 WordPress 서버에서 `fastcomments.com`(EU 계정의 경우 `eu.fastcomments.com`)으로 나가는(아웃바운드) HTTPS를 통해 이루어집니다. 댓글은 WordPress 서버가 FastComments를 폴링하여 WordPress로 다시 동기화되므로, FastComments가 사이트로 인바운드 연결을 열지는 않습니다. Pagely는 [외부 시스템의 인바운드 연결](https://support.pagely.com/hc/en-us/articles/25637195445019-Does-Pagely-Support-Custom-Scripts-Using-API-Connections-to-Connect-to-Our-External-CRM)에 대해서만 지원 티켓과 WAF의 IP 허용 목록 항목을 요구하므로, FastComments를 위해 Pagely 지원팀에 요청할 필요는 없습니다.