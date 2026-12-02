将以下代码复制到 `Custom Code` 弹窗中：

[inline-code-attrs-start title = 'FastComments Teachable 课程代码片段'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function fcLoad() {
        // 在每个课程中使用不同的值。
        var LESSON_ID = 'my-course-lesson-1';

        function tryLoad() {
            var container = document.getElementById('fastcomments-widget');
            if (!container || !window.FastCommentsUI) {
                return setTimeout(tryLoad, 500);
            }
            if (container.fastCommentsSetup) {
                return;
            }
            var pageUrl = window.location.href;
            var pageTitle = document.title;
            try {
                pageUrl = window.top.location.href;
                pageTitle = window.top.document.title;
            } catch (e) {
                // 跨域的 frame 无法读取父页面；保留 frame 自身的值。
            }
            window.FastCommentsUI(container, {
                tenantId: 'demo',
                urlId: LESSON_ID,
                url: pageUrl,
                pageTitle: pageTitle
            });
            container.fastCommentsSetup = true;
        }

        tryLoad();
    })();
</script>
[inline-code-end]

如果代码片段中包含 `tenantId: 'demo'`，说明你尚未登录 FastComments。请登录后重新复制代码片段，或者将 `demo` 替换为你的租户 ID。

### 设置课程 ID

将 `my-course-lesson-1` 修改为该课程独有的值，例如课程名称后跟课程编号。使用相同值的每个课程都会显示相同的评论串。

该代码片段显式设置 `urlId`，而不是从页面地址派生它。这样无论 Teachable 是直接在课程页面中渲染 Custom Code 块，还是在 frame 中渲染，每个课程的评论串都能保持独立。`url` 和 `pageTitle` 的值用于在通知邮件和审核工具中将评论链接回课程页面，在浏览器允许时会从课程页面读取。

粘贴代码后，点击 `Save`。