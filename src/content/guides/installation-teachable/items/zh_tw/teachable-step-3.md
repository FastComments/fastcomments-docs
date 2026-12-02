將以下程式碼複製到 `Custom Code` 彈出視窗中：

[inline-code-attrs-start title = 'FastComments Teachable 課程程式碼片段'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function fcLoad() {
        // 在每個課程中使用不同的值。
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
                // 跨來源的框架無法讀取父頁面；保留框架本身的值。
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

如果程式碼片段中包含 `tenantId: 'demo'`，表示您尚未登入 FastComments。請登入後重新複製程式碼片段，或將 `demo` 替換為您的租戶 ID。

### 設定課程 ID

將 `my-course-lesson-1` 更改為該課程專屬的唯一值，例如課程名稱加上課程編號。使用相同值的每個課程都會顯示相同的留言串。

此程式碼片段會明確設定 `urlId`，而不是從頁面網址推導出來。無論 Teachable 是直接在課程頁面中還是在框架內呈現 Custom Code 區塊，這都能讓每個課程的留言串保持獨立。`url` 和 `pageTitle` 的值用於在通知郵件和管理工具中將留言連結回課程，當瀏覽器允許時會從課程頁面讀取。

貼上程式碼後，點擊 `Save`。