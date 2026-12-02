WP Engine은 기본적으로 페이지를 600초(10분) 동안 캐시합니다([Manage Server and Browser Caching](https://wpengine.com/support/cache/)). FastComments 위젯은 방문자의 브라우저에서 렌더링됩니다: 캐시된 HTML에는 `<div id="fastcomments-widget">` 요소와 `cdn.fastcomments.com`(EU 계정의 경우 `cdn-eu.fastcomments.com`)에서 로드하는 스크립트가 포함되어 있습니다. WordPress에 로그인하지 않은 방문자의 경우, 페이지의 위젯 구성은 게시물만 식별하므로 동일한 캐시된 페이지를 모든 방문자에게 제공할 수 있습니다. 캐시를 지우지 않고도 새 댓글이 표시됩니다.

#### 활성화 후 캐시 지우기

플러그인이 활성화되기 전에 캐시된 페이지는 캐시 항목이 만료될 때까지 테마의 이전 댓글 섹션을 그대로 포함하고 있습니다. 즉시 업데이트하려면 FastComments 설정이 완료된 후 [Manage Server and Browser Caching](https://wpengine.com/support/cache/)의 두 가지 방법 중 하나를 사용하여 캐시를 한 번 지우십시오:

- WordPress 관리자: 기본 메뉴에서 `WP Engine` 탭을 클릭하고, `Caching`을 선택한 다음, `Clear All Caches`를 클릭합니다.
- User Portal: `Sites` 페이지에서 환경 이름을 클릭하고, 왼쪽 메뉴(`Manage` 아래)에서 `Cache`를 선택한 다음, `Clear all caches`를 선택합니다.

`Clear All Caches`는 Edge Full Page Cache가 활성화되어 있을 때 이를 함께 제거합니다.

#### 로그인 사용자 및 SSO

플러그인의 SSO 옵션이 활성화되면 각 페이지에 로그인한 WordPress 사용자를 위한 SSO 페이로드가 포함됩니다. WP Engine의 기본 캐시 제외 규칙에는 이름에 `wordpress_`가 포함되고 값이 설정된 쿠키가 있는 모든 요청이 포함되며, 여기에는 `wordpress_logged_in_` 쿠키가 해당되고, WP Engine은 [로그인한 사용자 세션이 페이지 캐시를 우회한다](https://wpengine.com/support/cookies-and-php-sessions/)고 명시하고 있습니다. 따라서 한 사용자의 SSO 페이로드가 포함된 페이지는 다른 방문자에게 제공되지 않습니다.

동일한 제외 규칙이 설정 페이지에서 전송되는 플러그인의 REST API 요청에도 적용되며, 이러한 요청은 관리자의 로그인 쿠키와 함께 전송됩니다.

#### Edge Full Page Cache 및 CDN

Edge Full Page Cache(EFPC)는 Global Edge Security 또는 Advanced Network에 있는 도메인의 경우 WP Engine의 네트워크에서 페이지 HTML을 캐시합니다. WP Engine의 문서에 따르면 EFPC는 사용자 지정 쿠키 제외를 따르지 않으며, 멤버십 및 LMS 플러그인의 페이지와 같이 PHP에서 개인화된 콘텐츠를 생성하는 페이지는 EFPC와 함께 제대로 작동하지 않을 수 있습니다. 도메인에 대해 EFPC가 활성화되어 있고 FastComments SSO가 켜져 있는 경우, 로그인한 페이지가 공유되지 않는지 확인하십시오: WordPress에 로그인하여 게시물을 연 다음, 동일한 게시물을 개인 브라우저 창에서 여십시오. 개인 창의 위젯은 로그인 상태로 표시되어서는 안 됩니다.

WP Engine CDN은 사이트의 정적 자산을 제공합니다. FastComments 스크립트와 위젯의 API 요청은 사이트의 도메인이 아닌 FastComments 서버로 전송되므로 WP Engine CDN은 이를 캐시하지 않습니다.