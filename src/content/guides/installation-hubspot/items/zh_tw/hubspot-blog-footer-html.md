部落格設定的 `Templates` 分頁中有 `Header HTML` 與 `Footer HTML` 區塊。HubSpot 會透過 `standard_footer_includes` HubL 變數輸出 Footer HTML,而頁面與部落格範本都必須將該變數放在結尾的 `</body>` 標籤之前。加入該處的程式碼會在每篇文章上執行,無需編輯部落格文章範本。

1. 在您的 HubSpot 帳戶中,點擊頂部導覽列的設定圖示。
2. 在左側邊欄中,前往 `Content` > `Blog`。
3. 如果帳戶有多個部落格,請在 `Current view` 下拉選單中選擇該部落格。
4. 點擊 `Templates` 分頁。
5. 選取 `Use custom header/footer HTML for blog posts`。若不勾選此選項,Footer HTML 也會套用到部落格列表頁,屆時列表頁會顯示自己的留言串。
6. 將下方的程式碼片段貼到部落格文章的 footer HTML 中。
7. 點擊左下角的 `Save`。

[inline-code-attrs-start title = 'HubSpot 部落格 Footer HTML 程式碼片段'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    (function () {
        // The widget is inserted after the first element matching this selector.
        var afterSelector = 'article';

        var container = document.getElementById('fastcomments-widget');
        if (!container) {
            container = document.createElement('div');
            container.id = 'fastcomments-widget';
            var anchor = document.querySelector(afterSelector);
            if (anchor) {
                anchor.insertAdjacentElement('afterend', container);
            } else {
                (document.querySelector('main') || document.body).appendChild(container);
            }
        }

        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: window.location.pathname
        });
    })();
</script>
[inline-code-end]

請將 `demo` 替換為您的租戶 ID,該 ID 顯示於 [FastComments 帳戶中的程式碼片段](https://fastcomments.com/auth/my-account/get-acct-code)。

此腳本會將小工具放置在頁面上第一個 `<article>` 元素之後。如果您的部落格文章範本沒有將文章包在 `<article>` 元素中,請將 `afterSelector` 設定為符合留言應跟隨元素(例如文章內容容器)的 CSS 選擇器。如果沒有任何元素符合,小工具會被附加到 `<main>` 元素的結尾,或在沒有 `<main>` 元素時附加到頁面結尾。

如果頁面上已存在 ID 為 `fastcomments-widget` 的元素,腳本會將小工具渲染到該元素中。

`urlId` 被設定為頁面路徑,因此每篇文章都有自己獨立的留言串,查詢參數或不同網域也不會建立獨立的留言串。變更文章的 URL slug 會改變其路徑,進而為該文章啟動一個全新的空白留言串。[程式化部落格文章範本](#hubspot-blog-post-template)方法則改以文章 ID 來識別留言串。