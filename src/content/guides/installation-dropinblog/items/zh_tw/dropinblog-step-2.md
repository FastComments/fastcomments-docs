程式碼片段編輯器會開啟。在內容區域上方，選擇 `Code View`，然後將以下程式碼貼入內容區域：

[inline-code-attrs-start title = 'DropInBlog FastComments 智慧程式碼片段'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    window.fcConfigs = [{
        target: '#fastcomments-widget',
        tenantId: 'demo'
    }];
</script>
[inline-code-end]

當您登入 FastComments 時，程式碼片段會包含您的租戶 ID 而非 `demo`。如果它仍然顯示 `tenantId: 'demo'`，請登入並重新載入此頁面，或將 `demo` 替換為您的租戶 ID。

在右側的 `Snippet Name` 中，輸入一個名稱，例如 `FastComments`。該名稱僅在 DropInBlog 內部顯示。保持 `Active` 開關為開啟狀態。

<div class="screenshot white-bg">
    <div class="title">程式碼片段編輯器中的 FastComments 程式碼</div>
    <img class="screenshot-image" src="/images/installation-guides/dropinblog-step-2-paste-code.png" alt="貼入 DropInBlog 智慧程式碼片段編輯器 Code View 的 FastComments 程式碼" />
</div>

當程式碼片段儲存後，編輯器會重新格式化程式碼並在 `<div>` 內加入一個 `<br>`。這不會影響留言區。