將以下程式碼複製到 `docs/javascripts/fastcomments.js`：

[inline-code-attrs-start title = 'docs/javascripts/fastcomments.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
(function () {
    var element = null;
    var config = null;
    var instance = null;
    var scriptAdded = false;

    function isDark() {
        return document.body.getAttribute('data-md-color-scheme') === 'slate';
    }

    function render() {
        var nextElement = document.getElementById('fastcomments-widget');
        if (nextElement === element) {
            return;
        }
        if (instance) {
            instance.destroy();
            instance = null;
        }
        element = nextElement;
        if (!element) {
            return;
        }
        var page = JSON.parse(element.getAttribute('data-page'));
        config = {
            tenantId: 'demo',
            urlId: page.urlId,
            pageTitle: page.pageTitle,
            hasDarkBackground: isDark()
        };
        if (page.url) {
            config.url = page.url;
        }
        instance = window.FastCommentsUI(element, config);
    }

    function onPageReady() {
        if (window.FastCommentsUI) {
            render();
            return;
        }
        if (scriptAdded || !document.getElementById('fastcomments-widget')) {
            return;
        }
        scriptAdded = true;
        var script = document.createElement('script');
        script.src = 'https://cdn.fastcomments.com/js/embed-v2.min.js';
        script.onload = render;
        document.body.appendChild(script);
    }

    new MutationObserver(function () {
        if (!instance || config.hasDarkBackground === isDark()) {
            return;
        }
        config.hasDarkBackground = isDark();
        instance = instance.update(config);
    }).observe(document.body, {
        attributes: true,
        attributeFilter: ['data-md-color-scheme']
    });

    if (window.document$) {
        window.document$.subscribe(onPageReady);
    } else if (document.readyState === 'loading') {
        document.addEventListener('DOMContentLoaded', onPageReady);
    } else {
        onPageReady();
    }
})();
[inline-code-end]

將 `demo` 替換為您的租戶 ID，可在 [FastComments 帳戶中的程式碼片段](https://fastcomments.com/auth/my-account/get-acct-code) 中找到。

如果您的帳戶位於歐盟（EU）區域，請將腳本位址更改為 `https://cdn-eu.fastcomments.com/js/embed-v2.min.js`，並在 `config` 物件中加入 `region: 'eu'`。

#### 即時載入

當啟用 `navigation.instant` 功能時，Material for MkDocs 會在不重新載入頁面的情況下替換頁面內容，並重新執行替換內容中的腳本。FastComments 程式碼位於單獨的檔案中，位於替換內容之外，因此即時導覽不會重複執行它。

Material for MkDocs 提供 `document$` observable，它會在首次頁面載入後以及每次即時導覽後發出事件。在每次事件中，程式碼會移除上一頁的小工具，並為新頁面建立一個新的。`embed-v2.min.js` 只會在第一個啟用留言功能的頁面上載入一次。如果 `document$` 不可用，程式碼會在頁面載入完成後執行。

#### 深色模式

Material for MkDocs 將目前使用的配色方案儲存在 `<body>` 元素的 `data-md-color-scheme` 屬性中。程式碼會從此屬性設定 `hasDarkBackground`，並在訪客使用配色切換器時更新小工具。

`slate` 是主題的深色配色方案。如果您的網站使用自訂的深色方案，請將 `isDark` 函式中的 `slate` 替換為該方案的名稱。