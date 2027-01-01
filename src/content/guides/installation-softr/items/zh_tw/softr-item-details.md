這些步驟適用於 Softr Classic 應用程式。

Item Details 區塊會在同一個頁面上顯示每一筆記錄。記錄由 URL 選取，例如 `https://yourapp.softr.app/item-details?recordId=XXXXX`。該頁面上的一個 Custom Code 區塊可服務所有記錄，程式碼會使用記錄 ID 來識別留言串。

1. 在 Softr Studio 中開啟包含 Item Details 區塊的頁面。
2. 在 Item Details 區塊下方新增一個區塊，選擇 `Static`，然後選擇 `Custom code`。
3. 開啟區塊設定並貼上以下程式碼：

[inline-code-attrs-start title = 'FastComments Softr Item Details 程式碼'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function () {
        var recordId = new URLSearchParams(window.location.search).get('recordId');

        if (!recordId) {
            // Softr SEO URL 以 /r/ 加上記錄 ID 結尾。
            var match = window.location.pathname.match(/\/r\/([^\/]+)\/?$/);
            recordId = match ? match[1] : null;
        }

        // 沒有記錄就沒有可顯示的留言串。
        if (!recordId) {
            return;
        }

        window.fcConfigs = [{
            tenantId: 'demo',
            urlId: 'softr-record-' + recordId,
            url: window.location.href,
            pageTitle: document.title
        }];
    })();
</script>
[inline-code-end]

將 `demo` 替換為您的租戶 ID，該 ID 顯示於[帳戶代碼頁面](https://fastcomments.com/auth/my-account/get-acct-code)。

發佈應用程式，然後從您的清單中開啟兩筆記錄。每筆記錄都有自己獨立的留言串。

#### 記錄 URL

Softr 文件中記錄有兩種 URL 形式:`recordId` 查詢參數,以及 SEO 形式 `https://yourdomain.com/page-name/SEO-slug/r/recordID`。程式碼可從任一形式讀取記錄 ID。

如果 URL 中不含記錄 ID,程式碼將不會渲染小工具。

#### 使用多個 Item Details 頁面

留言串是由記錄 ID 識別,而非由頁面識別。如果兩個 Item Details 頁面顯示同一筆記錄,兩者將顯示相同的留言。若要將留言串分開,請在其中一個頁面上更改 `softr-record-` 前綴。詳情請參閱 [URL ID](/guide-customizations-and-configuration.html#url-id)。