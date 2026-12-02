在主題 HTML 中，找到 `{/block:Posts}` 結束標籤。Tumblr 會為每篇文章各渲染一次 `{block:Posts}` 與 `{/block:Posts}` 之間的所有內容。將以下程式碼直接貼在 `{/block:Posts}` 之前：

[inline-code-attrs-start title = 'Tumblr FastComments 程式碼'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{block:PermalinkPage}
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: '{PostID}',
        url: {JSPermalink}
    });
</script>
{/block:PermalinkPage}
[inline-code-end]

當你登入 FastComments 後，此程式碼片段會以你的租戶 ID 取代 `demo`。如果它仍然顯示 `tenantId: 'demo'`，請登入並重新載入此頁面，或將 `demo` 替換為你的租戶 ID。

若要檢查結果，請點擊 `Update Preview`。完成後，點擊返回箭頭，然後點擊 `Save`。

此程式碼的運作方式如下：

- `{block:PermalinkPage}` 僅在文章永久連結頁面上渲染其內容，因此小工具不會被加入到列出多篇文章的頁面。
- `{PostID}` 是文章的數字 ID，並被用作 `urlId`。即使文章的永久連結變更，留言串仍會保持與該文章的關聯。
- `{JSPermalink}` 會將文章的永久連結輸出為 JavaScript 字串，包含引號。它會被儲存為通知與審核工具中指向該文章的連結。

若要將小工具放置在永久連結頁面的其他位置，請將程式碼移動到 `{block:Posts}` 區塊內的其他位置。