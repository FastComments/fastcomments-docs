复制以下代码片段。如果 `tenantId` 为 `demo`，请登录您的 FastComments 账户并重新加载此页面，以便代码片段包含您的租户 ID。

[inline-code-attrs-start title = 'FastComments LearnWorlds 课程代码片段'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function fcLoad() {
        // 为每个嵌入活动更改此值。每个值都是一个独立的评论线程。
        var threadId = 'my-course-activity-1';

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
                urlId: threadId,
                url: pageWindow.location.href,
                pageTitle: pageWindow.document.title
            });
            container.fastCommentsSetup = true;
        }

        tryLoad();
    })();
</script>
[inline-code-end]

在粘贴之前，请更改 `threadId` 的值。`threadId` 的值会作为 `urlId` 传递给组件，用于标识评论线程。请为每个嵌入活动使用不同的值，例如 `intro-course-lesson-1`。两个使用相同值的活动将显示相同的评论。详情请参阅 [URL ID](/guide-customizations-and-configuration.html#url-id)。

将代码片段粘贴到嵌入学习活动的代码字段中，然后点击 `Save`。

该代码片段在可能的情况下会从顶层浏览器窗口读取页面地址和标题，否则从其自身窗口读取。这些值会与每条评论一起存储，并用于通知和审核仪表板中的链接。