1. 在知識庫入口網站中，前往 `Settings` > `Knowledge base site`。
2. 在左側導覽窗格中，開啟 `Site customization` 並點擊 `Custom CSS & JavaScript`。
3. 選擇 `JavaScript` 分頁。
4. 貼上下列程式碼。如果編輯器中已有程式碼，請將其貼在現有程式碼之後。

[inline-code-attrs-start title = 'Document360 FastComments JavaScript'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
(function () {
    var TENANT_ID = 'demo';
    // 知識庫預設語言的語言代碼。
    var DEFAULT_LANGUAGE = 'en';

    var container = null;
    var instance = null;
    var currentPath = null;

    // 回傳 false 以在文章上隱藏留言。
    function shouldShowComments(path) {
        return true;
    }

    function render() {
        var main = document.getElementById('main-content');
        // 只有文章頁面才包含 d360-article-content 元素。
        if (!window.FastCommentsUI || !main || !document.querySelector('d360-article-content')) {
            return;
        }

        var path = window.location.pathname
            .replace('/' + DEFAULT_LANGUAGE + '/', '/')
            .replace(/\/+$/, '');
        if (path === currentPath && container && container.isConnected) {
            return;
        }

        if (instance) {
            instance.destroy();
            instance = null;
        }
        if (container) {
            container.remove();
            container = null;
        }
        currentPath = path;

        if (!shouldShowComments(path)) {
            return;
        }

        container = document.createElement('div');
        main.appendChild(container);
        instance = window.FastCommentsUI(container, {
            tenantId: TENANT_ID,
            urlId: path,
            url: window.location.origin + window.location.pathname
        });
    }

    window.addEventListener('articleload', render);

    var script = document.createElement('script');
    script.src = 'https://cdn.fastcomments.com/js/embed-v2.min.js';
    script.onload = render;
    document.head.appendChild(script);
})();
[inline-code-end]

5. 將 `demo` 替換為您的租戶 ID，該 ID 顯示在 [FastComments 帳戶中的程式碼片段](https://fastcomments.com/auth/my-account/get-acct-code) 中。
6. 如果您的知識庫預設語言不是英文，請將 `en` 替換為其語言代碼。
7. 點擊 `Save`。

`JavaScript` 分頁僅接受 JavaScript。請勿在程式碼前後加上 `<script>` 標籤。

如果您的 FastComments 帳戶位於 EU 區域，請從 `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` 載入指令碼，並在傳遞給 `window.FastCommentsUI` 的物件中加入 `region: 'eu'`。

此程式碼的行為如下：

- FastComments 指令碼只會載入一次。Document360 在每次文章內容更新時都會觸發 `articleload` 事件，而 `render` 會在每次事件時執行。
- 當讀者開啟另一篇文章時，先前的元件會透過 `destroy()` 移除，並為新文章建立新的元件。
- 元件會放置在主要內容區域的末尾，位於文章、意見回饋提示與相關文章之下。
- 首頁不包含文章，因此元件不會出現在首頁。

元素 ID `main-content` 與元素名稱 `d360-article-content` 來自 Document360 網站的標記，並未在 Document360 的文件中說明。如果元件在 Document360 更新後停止顯示，請檢查兩者在文章頁面上是否仍然存在。