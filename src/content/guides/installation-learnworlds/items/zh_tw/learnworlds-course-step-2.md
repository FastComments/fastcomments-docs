複製以下程式碼片段。如果 `tenantId` 是 `demo`，請登入您的 FastComments 帳號並重新載入此頁面，讓程式碼片段包含您的租戶 ID。

[inline-code-attrs-start title = 'FastComments LearnWorlds 課程程式碼片段'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function fcLoad() {
        // 為每個 Embed 學習活動更改此值。每個值都是一個獨立的留言串。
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

在貼上之前，請先更改 `threadId` 的值。`threadId` 的值會以 `urlId` 的形式傳遞給小工具，用於識別留言串。請為每個 Embed 學習活動使用不同的值，例如 `intro-course-lesson-1`。兩個使用相同值的活動會顯示相同的留言。詳情請參閱 [URL ID](/guide-customizations-and-configuration.html#url-id)。

將程式碼片段貼到 Embed 學習活動的程式碼欄位中，然後點擊 `Save`。

程式碼片段會在可行時從頂層瀏覽器視窗讀取頁面網址和標題，否則從其自身的視窗讀取。這些值會與每則留言一起儲存，並用於通知和審核儀表板中的連結。