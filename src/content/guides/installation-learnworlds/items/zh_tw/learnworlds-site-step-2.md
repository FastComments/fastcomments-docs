複製以下程式碼片段。如果 `tenantId` 是 `demo`，請登入您的 FastComments 帳號並重新載入此頁面，這樣程式碼片段就會包含您的租戶 ID。

[inline-code-attrs-start title = 'FastComments LearnWorlds 頁面程式碼片段'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

然後：

1. 將程式碼片段貼到側邊表單中的 `Embeddable script` 方框內。
2. 點擊 `Update`。
3. 點擊 `Save` 以儲存頁面。

LearnWorlds 只會在頁面更新後或預覽時才會渲染嵌入內容，因此在此之前留言區可能不會出現在編輯器中。

此程式碼片段使用頁面路徑作為 `urlId`，因此同一個程式碼片段可以貼到多個頁面上，而每個頁面都會擁有自己的留言串。