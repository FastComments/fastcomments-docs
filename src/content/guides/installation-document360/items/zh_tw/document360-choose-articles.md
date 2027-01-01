自訂 JavaScript 適用於整個專案，包括所有工作區和語言。若只想在部分文章顯示留言，請替換 [步驟 2](#document360-add-javascript) 程式碼中的 `shouldShowComments` 函式。該函式會接收文章的路徑，並回傳 `true` 以顯示留言，或回傳 `false` 以隱藏留言。

文章的 slug 是其 URL 的最後一段。例如，`docs.example.com/docs/set-up-billing` 的 slug 是 `set-up-billing`。

#### 排除文章

[inline-code-attrs-start title = '在選定文章上隱藏留言'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    var excludedSlugs = ['terms-of-service', 'release-notes'];
    return excludedSlugs.indexOf(path.split('/').pop()) === -1;
}
[inline-code-end]

#### 僅包含選定的文章

[inline-code-attrs-start title = '僅在選定文章上顯示留言'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    var includedSlugs = ['set-up-billing', 'troubleshooting'];
    return includedSlugs.indexOf(path.split('/').pop()) !== -1;
}
[inline-code-end]

#### 將留言限制於某個工作區

在有多個工作區的專案中，文章 URL 可以包含工作區的 slug，例如 `docs.example.com/v1/docs/set-up-billing`。請將 `/v1/` 替換為您工作區的路徑段：

[inline-code-attrs-start title = '在單一工作區顯示留言'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    return path.indexOf('/v1/') !== -1;
}
[inline-code-end]

`Connections` > `Integrations` 中的 `Code inclusion/exclusion conditions` 適用於整合。它們不適用於 `JavaScript` 分頁中的程式碼。