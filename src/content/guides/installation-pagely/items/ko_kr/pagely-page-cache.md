PressCACHE는 Pagely의 NGINX 기반 페이지 캐시입니다. FastComments 위젯은 방문자의 브라우저에서 렌더링됩니다: 캐시된 HTML에는 `<div id="fastcomments-widget">` 요소와 `cdn.fastcomments.com`(EU 계정의 경우 `cdn-eu.fastcomments.com`)에서 로드하는 스크립트가 포함되어 있습니다. WordPress에 로그인하지 않은 방문자의 경우 페이지의 위젯 구성은 게시물만 식별하므로, 동일한 캐시된 페이지를 모든 방문자에게 제공할 수 있습니다. 새 댓글은 캐시를 비우지 않아도 나타납니다.

#### 활성화 후 캐시 비우기

플러그인이 활성화되기 전에 캐시된 페이지에는 여전히 테마의 이전 댓글 섹션이 포함되어 있습니다. PressCACHE는 게시물이 수정되거나 게시될 때 [관련 페이지를 자동으로 비웁니다](https://support.pagely.com/hc/en-us/articles/212827958-What-Is-PressCACHE-and-How-Does-It-Work)만, 플러그인을 활성화하는 것은 어떤 게시물도 수정하지 않습니다. FastComments 설정이 완료되면 Pagely의 [캐시 비우기 안내](https://support.pagely.com/hc/en-us/articles/200236950-How-Do-I-Purge-All-the-Cached-Pages-Assets-for-My-Site)에 있는 방법 중 하나를 사용하여 캐시된 모든 페이지를 한 번 비우세요:

- WordPress 관리자: `Pagely`를 클릭한 다음 `App Dashboard`를 클릭하고 `Purge All Caches + CDN`을 누릅니다.
- Atomic 제어판: 왼쪽 메뉴에서 `Apps`를 클릭하고 앱을 선택한 다음, 앱 이름 아래의 CDN 아이콘을 클릭하고 `Purge Cache`를 클릭합니다. `Last Purged` 날짜가 현재 시간으로 업데이트됩니다.
- SSH를 통한 WP-CLI, 사이트의 홈 디렉터리에서 실행 ([Clearing Your WordPress Site's Cache with WP-CLI](https://support.pagely.com/hc/en-us/articles/360030638852-Clearing-Your-WordPress-Site-s-Cache-with-WP-CLI)):

[inline-code-attrs-start title = 'Pagely 페이지 캐시 및 CDN 비우기'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp pagely purge-nginx '*'
wp pagely purge-cdn
[inline-code-end]

#### 로그인 사용자 및 SSO

플러그인의 SSO 옵션이 활성화되면 각 페이지에 로그인한 WordPress 사용자를 위한 SSO 페이로드가 포함됩니다. PressCACHE는 WordPress에 로그인한 방문자에게 캐시된 페이지를 제공하지 않으므로([What Is PressCACHE and How Does It Work](https://support.pagely.com/hc/en-us/articles/212827958-What-Is-PressCACHE-and-How-Does-It-Work)), 한 사용자의 SSO 페이로드가 포함된 페이지는 다른 방문자에게 제공되지 않습니다.

Pagely는 로그인 사용자에게 캐시된 페이지를 제공하는 키를 포함하여 [사용자 지정 캐시 키](https://support.pagely.com/hc/en-us/articles/26510177053339-Does-Pagely-Allow-Custom-Caching-Rules)를 설정할 수 있습니다. FastComments SSO가 활성화되어 있는 동안에는 로그인 사용자를 위해 페이지를 캐시하는 규칙을 사용하지 마세요.

#### PressCDN

[PressCDN](https://support.pagely.com/hc/en-us/articles/360006614192-PressCDN)은 CSS, JavaScript, 이미지, 글꼴과 같은 사이트의 정적 자산을 전달합니다. FastComments 스크립트와 위젯의 API 요청은 사이트의 도메인이 아닌 FastComments 서버로 전송되므로, PressCDN은 이를 캐시하지 않습니다.