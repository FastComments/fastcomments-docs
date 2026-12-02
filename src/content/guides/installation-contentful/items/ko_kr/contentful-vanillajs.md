템플릿에서 HTML을 렌더링하는 프론트엔드, 또는 FastComments 프레임워크 라이브러리를 사용하지 않는 프론트엔드는 FastComments VanillaJS 스크립트로 위젯을 로드할 수 있습니다. 템플릿은 항목의 `sys.id`를 위젯 컨테이너의 `data-entry-id` 속성에 작성하고, 스크립트는 이를 `urlId`로 위젯에 전달합니다.

항목을 렌더링하는 템플릿에, 댓글이 표시되어야 하는 위치에 다음을 추가하세요. `ENTRY_ID`를 항목의 `sys.id`를 출력하는 템플릿 표현식으로 교체하세요.

[inline-code-attrs-start title = 'Contentful FastComments 코드'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget" data-entry-id="ENTRY_ID"></div>
<script>
    (function () {
        var container = document.getElementById('fastcomments-widget');
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: container.getAttribute('data-entry-id')
        });
    })();
</script>
[inline-code-end]

FastComments에 로그인되어 있다면, 위의 스니펫에 귀하의 테넌트 ID가 포함되어 있습니다. 그렇지 않은 경우 `demo`를 귀하의 테넌트 ID로 교체하세요.

EU 지역 계정의 경우, `https://cdn-eu.fastcomments.com/js/embed-v2.min.js`에서 스크립트를 로드하고 구성 객체에 `region: 'eu'`를 추가하세요.

`contentful` 라이브러리를 사용하여 브라우저에서 항목을 가져오는 단일 페이지 애플리케이션에서는, 속성에서 읽는 대신 `entry.sys.id`를 `urlId`에 직접 전달하세요.

FastComments는 다른 프론트엔드 프레임워크용 라이브러리도 제공합니다. 각 라이브러리는 동일한 방식으로 항목 ID를 받는 `urlId` 옵션을 지원합니다:

- [Astro](/guide-lib-astro.html)
- [Vue](/guide-lib-vue-next.html)
- [React](/guide-lib-react.html)