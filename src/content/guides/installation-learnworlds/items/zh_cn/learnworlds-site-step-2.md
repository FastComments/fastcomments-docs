复制以下代码片段。如果 `tenantId` 为 `demo`，请登录您的 FastComments 账户并重新加载此页面，以便代码片段包含您的租户 ID。

[inline-code-attrs-start title = 'FastComments LearnWorlds 页面代码片段'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

然后：

1. 将代码片段粘贴到侧边表单中的 `Embeddable script` 输入框内。
2. 点击 `Update`。
3. 点击 `Save` 保存页面。

LearnWorlds 仅在页面更新后或预览时才会渲染嵌入内容，因此在此之前编辑器中可能不会显示评论区域。

该代码片段使用页面路径作为 `urlId`，因此同一段代码可以粘贴到多个页面上，每个页面都会拥有自己的评论线程。