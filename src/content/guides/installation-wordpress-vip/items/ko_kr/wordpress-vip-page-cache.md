WordPress VIP 페이지 캐시는 기본적으로 `200` 응답을 30분 동안 저장합니다([Default page cache responses](https://docs.wpvip.com/caching/page-cache/default-responses/)). FastComments 위젯은 방문자의 브라우저에서 렌더링됩니다: 캐시된 HTML에는 `<div id="fastcomments-widget">` 요소와 `cdn.fastcomments.com`에서 로드되는 스크립트(EU 계정의 경우 `cdn-eu.fastcomments.com`)가 포함되어 있습니다. WordPress에 로그인하지 않은 방문자의 경우 페이지의 위젯 설정은 게시물만 식별하므로, 동일한 캐시된 페이지를 모든 방문자에게 제공할 수 있습니다. 새 댓글은 캐시를 비우지 않고도 나타납니다.

#### 로그인한 사용자와 SSO

플러그인의 SSO 옵션이 활성화되어 있으면 각 페이지에는 로그인한 WordPress 사용자를 위한 SSO 페이로드가 포함됩니다. 로그인한 WordPress 사용자의 요청은 페이지 캐시를 우회하므로, 한 사용자의 SSO 페이로드가 포함된 페이지가 다른 방문자에게 제공되지 않습니다.

동일한 규칙이 플러그인의 설정 페이지와 관리자의 로그인 쿠키와 함께 전송되는 REST API 요청에도 적용됩니다.

#### 설정 후 캐시 비우기

FastComments 설정이 완료되기 전에 캐시된 페이지는 캐시 항목이 만료될 때까지 테마의 이전 댓글 섹션을 표시합니다. 특정 페이지를 즉시 업데이트하려면 [page cache purge tools](https://docs.wpvip.com/how-tos/flush-the-page-cache/) 중 하나를 사용하세요:

- WordPress 관리자 툴바: 로그인한 상태로 게시물을 열고 `Purge Page Cache`를 클릭합니다.
- WordPress 관리자: `VIP > Purge Cache`로 이동하여 `Purge a specific URL`을 선택하고 전체 URL을 입력합니다.
- VIP Dashboard: 환경을 선택하고 `Performance > Cache`로 이동하여 최대 4,000개의 URL을 한 줄에 하나씩 입력한 후 `Purge`를 선택합니다.
- VIP-CLI: URL을 `cache purge-url`에 전달합니다:

[inline-code-attrs-start title = 'VIP-CLI로 게시물 캐시 비우기'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
vip @<app>.<env> cache purge-url https://example.com/first-post/ https://example.com/second-post/
[inline-code-end]

`VIP > Purge Cache`에는 사이트 전체의 캐시를 비우는 옵션도 있습니다. WordPress VIP는 전체 캐시 비우기가 일시적인 불안정성과 성능 문제를 일으킬 수 있다고 경고합니다. 이 옵션을 사용하지 않아도 캐시된 페이지는 30분 이내에 업데이트됩니다.