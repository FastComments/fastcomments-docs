將以下程式碼貼到留言區應出現的位置，例如直接放在 `</body>` 結束標籤之前：

[inline-code-attrs-start title = 'Neocities FastComments 程式碼'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo'
    });
</script>
[inline-code-end]

當您登入 FastComments 後，此程式碼片段會以您的租戶 ID 取代 `demo`。如果它仍然顯示 `tenantId: 'demo'`，請登入並重新載入此頁面，或將 `demo` 替換為您的租戶 ID。

`<div>` 是小工具渲染的容器。若要將留言區放置在頁面上的其他位置，請移動 `<div>`，並將兩個 `<script>` 標籤保留在其後面。