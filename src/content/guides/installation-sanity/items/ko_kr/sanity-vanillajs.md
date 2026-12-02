Astro, Nuxt, 서버 렌더링 템플릿 등 React를 사용하지 않는 프론트엔드는 FastComments 스크립트로 위젯을 로드할 수 있습니다. 게시물을 렌더링하는 템플릿이 문서의 `_id`를 `data-document-id` 속성에 작성하고, 스크립트가 이를 `urlId`로 위젯에 전달합니다:

[inline-code-attrs-start title = 'Sanity FastComments 코드'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget" data-document-id="SANITY_DOCUMENT_ID"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    (function () {
        var container = document.getElementById('fastcomments-widget');
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: container.getAttribute('data-document-id'),
            url: window.location.origin + window.location.pathname
        });
    })();
</script>
[inline-code-end]

FastComments에 로그인되어 있다면 위 스니펫에 여러분의 테넌트 ID가 포함되어 있습니다. 그렇지 않다면 `demo`를 여러분의 테넌트 ID로 교체하세요.

`SANITY_DOCUMENT_ID`를 게시된 문서의 `_id`를 출력하는 템플릿 표현식으로 교체하세요. 예를 들어 Astro 컴포넌트에서는 `data-document-id={post._id}`로, Vue 템플릿에서는 `:data-document-id="post._id"`로 작성합니다.

FastComments 계정이 EU 리전에 있는 경우, 스크립트를 `https://cdn-eu.fastcomments.com/js/embed-v2.min.js`에서 로드하고 `window.FastCommentsUI`에 전달하는 객체에 `region: 'eu'`를 추가하세요.

FastComments는 [Astro](/guide-lib-astro.html), [Vue](/guide-lib-vue-next.html), [Svelte](/guide-lib-svelte.html)를 포함한 다른 프레임워크용 컴포넌트 라이브러리도 제공합니다. 이 라이브러리들을 사용할 때는 `_id`를 댓글 위젯의 `urlId` 옵션으로 전달하세요.