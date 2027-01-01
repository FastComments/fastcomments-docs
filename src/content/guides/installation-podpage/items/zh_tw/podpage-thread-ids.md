每個頁面都有自己獨立的留言串。預設情況下,小工具會以頁面網址來識別留言串,因此同一段程式碼可以貼到多個自訂頁面上。

變更頁面的 slug,或將自訂網域連結到網站,都會改變頁面網址。此時頁面會顯示一個全新的空白留言串。若要在網址變更時保留原本的留言串,請將 `urlId` 設為固定值:

[code-example-start config = {urlId: 'podpage-community'}; linesToHighlight = [6]; title = '使用固定留言串 ID 的 FastComments Podpage 程式碼'; code-example-end]

在每個頁面上使用不同的 `urlId` 值。具有相同值的頁面會顯示相同的留言。請在頁面收到留言之前設定此值,因為在原本頁面網址下留下的留言,不會顯示在新的 `urlId` 之下。

更多資訊請參閱 [urlId 文件](/guide-customizations-and-configuration.html#url-id)。