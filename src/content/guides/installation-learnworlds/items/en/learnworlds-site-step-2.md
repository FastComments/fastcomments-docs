Copy the following snippet. If the `tenantId` is `demo`, sign in to your FastComments account and reload this page so the snippet contains your tenant ID.

[inline-code-attrs-start title = 'FastComments LearnWorlds Page Snippet'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Then:

1. Paste the snippet into the `Embeddable script` box in the sideform.
2. Click `Update`.
3. Click `Save` to save the page.

LearnWorlds renders embeds only after the page is updated or when previewing, so the comment area may not appear in the editor until then.

The snippet uses the page path as the `urlId`, so the same snippet can be pasted on multiple pages and each page gets its own comment thread.
