다음 스니펫을 복사하세요. `tenantId`가 `demo`인 경우, FastComments 계정에 로그인한 후 이 페이지를 새로고침하면 스니펫에 귀하의 테넌트 ID가 포함됩니다.

[inline-code-attrs-start title = 'FastComments LearnWorlds 페이지 스니펫'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function fcLoad() {
        function getPageWindow() {
            try {
                if (window.top.location.href) {
                    return window.top;
                }
            } catch (e) {}
            return window;
        }

        function tryLoad() {
            var container = document.getElementById('fastcomments-widget');
            if (!container || !window.FastCommentsUI) {
                return setTimeout(tryLoad, 500);
            }
            if (container.fastCommentsSetup) {
                return;
            }
            var pageWindow = getPageWindow();
            window.FastCommentsUI(container, {
                tenantId: 'demo',
                urlId: pageWindow.location.pathname,
                url: pageWindow.location.href,
                pageTitle: pageWindow.document.title
            });
            container.fastCommentsSetup = true;
        }

        tryLoad();
    })();
</script>
[inline-code-end]

그 다음:

1. 사이드폼의 `Embeddable script` 상자에 스니펫을 붙여넣습니다.
2. `Update`를 클릭합니다.
3. `Save`를 클릭하여 페이지를 저장합니다.

LearnWorlds는 페이지가 업데이트된 후 또는 미리보기 시에만 임베드를 렌더링하므로, 그 전까지는 편집기에서 댓글 영역이 나타나지 않을 수 있습니다.

이 스니펫은 페이지 경로를 `urlId`로 사용하므로, 동일한 스니펫을 여러 페이지에 붙여넣을 수 있으며 각 페이지는 자체 댓글 스레드를 갖게 됩니다.