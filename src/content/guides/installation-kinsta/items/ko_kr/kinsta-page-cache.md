Kinsta는 서버 수준에서 전체 페이지를 캐싱하며, Edge Caching이 활성화된 경우 Cloudflare 네트워크에서도 캐싱합니다. FastComments는 별도의 제외 설정이나 캐시 규칙 없이 두 캐시와 모두 호환됩니다.

#### 익명 방문자

플러그인은 `<div id="fastcomments-widget">` 요소와 `cdn.fastcomments.com`에서 로드되어 `FastCommentsUI`를 호출하는 스크립트를 출력합니다. 댓글은 방문자의 브라우저에서 로드되며 HTML에 렌더링되지 않습니다. WordPress에 로그인하지 않은 방문자의 경우, 페이지의 위젯 구성은 게시물만 식별하므로 동일한 캐시된 페이지를 모든 방문자에게 제공할 수 있습니다. 캐시를 지우지 않고도 새 댓글이 표시됩니다.

#### 로그인 사용자 및 SSO

플러그인에서 SSO가 활성화되면 페이지 HTML에 로그인한 WordPress 사용자의 SSO 페이로드가 포함됩니다. Kinsta는 로그인한 사용자에게 캐시된 페이지를 제공하지 않습니다:

- Kinsta의 서버 캐시는 WordPress 로그인 쿠키를 감지하여 해당 요청에 대해 캐시를 우회합니다 ([Kinsta: WordPress cookies and PHP sessions](https://kinsta.com/blog/wordpress-cookies-php-sessions/)).
- Edge Caching은 사용자가 로그인한 경우 캐시를 우회합니다 ([Kinsta Docs: Edge Caching](https://kinsta.com/docs/wordpress-hosting/caching/edge-caching/)).

따라서 사용자의 SSO 페이로드는 캐시된 페이지에 저장되거나 다른 방문자에게 제공되지 않습니다. SSO 설정은 [WordPress 가이드](/guide-installation-wordpress.html)에 설명되어 있습니다.

#### 캐시 지우기

플러그인을 설치, 구성 또는 제거한 후에는 캐시된 페이지가 변경 사항을 반영하도록 캐시를 지우세요. 캐시된 페이지는 기본적으로 24시간 후 만료됩니다.

- MyKinsta에서 `Sites > sitename > Caching > Server Caching`으로 이동하여 `Clear cache`를 클릭합니다. Edge Caching이 활성화된 경우 `Caching > Edge Caching`에서도 지우세요. 이는 엣지 캐시만 지웁니다.
- WordPress 대시보드에서 관리 툴바의 `Clear Caches`를 클릭하거나 왼쪽 탐색의 `Kinsta Cache` 페이지를 사용합니다. 둘 다 Kinsta가 사이트에 설치하는 Kinsta MU 플러그인에서 제공됩니다.
- SSH를 통해 WP-CLI를 사용하는 경우 `wp kinsta cache purge --all`을 실행합니다.

FastComments 대시보드에서 수행한 위젯 사용자 지정은 캐시를 지울 필요가 없습니다. 위젯이 브라우저에서 이를 로드하기 때문입니다.