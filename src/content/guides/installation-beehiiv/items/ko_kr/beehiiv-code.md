두 빌더와 댓글이 있어야 하는 모든 페이지에서 동일한 코드가 사용됩니다:

[inline-code-attrs-start title = 'FastComments beehiiv 코드'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div class="fastcomments-container">
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        (function () {
            if (window.fastCommentsTimer) {
                return;
            }

            var instance, renderedContainer, renderedPath;

            function render() {
                var container = document.getElementById('fastcomments-widget');
                var path = window.location.pathname;

                if (!container || !window.FastCommentsUI) {
                    return;
                }
                if (container === renderedContainer && path === renderedPath) {
                    return;
                }
                if (instance) {
                    instance.destroy();
                }

                renderedContainer = container;
                renderedPath = path;
                instance = window.FastCommentsUI(container, {
                    tenantId: 'demo',
                    urlId: path,
                    url: window.location.origin + path,
                    pageTitle: document.title
                });
            }

            window.fastCommentsTimer = setInterval(render, 500);
            render();
        })();
    </script>
</div>
[inline-code-end]

`demo`를 [계정 코드 페이지](https://fastcomments.com/auth/my-account/get-acct-code)에 표시된 테넌트 ID로 교체하세요.

#### 댓글 스레드

이 코드는 페이지 경로(예: `/community`)를 댓글 스레드를 식별하는 `urlId`로 사용합니다. 쿼리 매개변수는 경로의 일부가 아닙니다. `utm_source`와 같은 매개변수가 포함된 이메일의 링크를 따라 들어온 독자는 페이지를 직접 연 독자와 동일한 스레드를 보게 됩니다.

페이지의 슬러그가 변경되면 경로가 변경되고 새 스레드가 사용됩니다.

하나의 FastComments 계정을 여러 beehiiv 웹사이트에서 사용하는 경우, 예를 들어 `urlId: 'my-newsletter' + path`처럼 웹사이트마다 다른 접두사를 추가하세요. 그렇지 않으면 두 웹사이트에서 동일한 경로를 가진 페이지가 스레드를 공유하게 됩니다. 자세한 내용은 [URL ID](/guide-customizations-and-configuration.html#url-id)를 참조하세요.

#### 페이지 로드 없는 탐색

beehiiv의 문서는 게시된 웹사이트가 각 페이지마다 새 문서를 로드하는지, 아니면 방문자가 페이지 사이를 이동할 때 스크립트가 다시 실행되는지 명시하지 않습니다. 이 코드는 초당 두 번 페이지 경로를 확인합니다. 경로가 변경되면 위젯을 제거하고 새 경로에 해당하는 스레드를 로드합니다.