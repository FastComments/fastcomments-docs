將以下程式碼複製到 `scripts/fastcomments.js` 中：

[inline-code-attrs-start title = 'Hexo FastComments Script'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo.extend.injector.register('body_end', `
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    (function () {
        var container = document.createElement('div');
        container.id = 'fastcomments-widget';
        var article = document.querySelector('article');
        if (article) {
            article.insertAdjacentElement('afterend', container);
        } else {
            document.body.appendChild(container);
        }
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: window.location.pathname
        });
    })();
</script>
`, 'post');
[inline-code-end]

如果您已登入 FastComments，上述程式碼片段會包含您的租戶 ID。否則，請將 `demo` 替換為您的租戶 ID。

此腳本的行為如下：

- `hexo.extend.injector.register` 會在每個產生頁面的結尾 `</body>` 標籤之前插入 HTML。
- 第三個參數 `post` 將注入範圍限制在文章頁面，也就是 Hexo 的 `is_post()` 輔助函式回傳 `true` 的頁面。首頁、彙整、分類、標籤與獨立頁面不會收到此小工具。若文章在其 front-matter 中設定了不同的 `layout`，則會以該版面名稱而非 `post` 進行比對。
- 小工具容器會放置在頁面上第一個 `<article>` 元素之後。如果主題未使用 `<article>` 元素，容器則會加在頁面主體的結尾。
- `urlId` 被設定為文章的路徑，例如 `/2026/01/15/hello-world/`。文章的留言串由此路徑識別，因此同一個留言串會在本機預覽伺服器與已部署的網站上載入。如果您之後變更 `_config.yml` 中的 `permalink` 或 `root` 設定，路徑會改變，現有的留言串將無法再與其文章配對。

注入的值是在 Hexo 啟動時一次性產生的，因此程式碼會在瀏覽器中透過 `window.location.pathname` 讀取頁面路徑，而不是使用 `page.path` 這類模板變數。