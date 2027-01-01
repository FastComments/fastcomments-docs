兩種建構器以及每個需要留言的頁面都使用相同的程式碼：

[inline-code-attrs-start title = 'FastComments beehiiv 程式碼'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

請將 `demo` 替換為您的租戶 ID，該 ID 顯示在[帳戶代碼頁面](https://fastcomments.com/auth/my-account/get-acct-code)上。

#### 留言串

此程式碼使用頁面路徑（例如 `/community`）作為識別留言串的 `urlId`。查詢參數不屬於路徑的一部分。因此，透過電子郵件連結並帶有 `utm_source` 等參數進入的讀者，與直接開啟頁面的讀者會看到相同的留言串。

如果頁面的 slug 變更，其路徑也會隨之改變，並使用新的留言串。

如果一個 FastComments 帳戶用於多個 beehiiv 網站，請為每個網站加上不同的前綴，例如 `urlId: 'my-newsletter' + path`。否則，兩個網站上路徑相同的頁面將共用同一個留言串。詳情請參閱 [URL ID](/guide-customizations-and-configuration.html#url-id)。

#### 無需重新載入頁面的導覽

beehiiv 的文件並未說明已發布的網站是否會為每個頁面載入新文件，或訪客在頁面之間移動時腳本是否會重新執行。此程式碼每秒檢查兩次頁面路徑。當路徑變更時，它會移除小工具並為新路徑載入對應的留言串。