1. 在 Podpage 儀表板中，前往 `Pages` 並開啟應包含留言的自訂頁面。若要建立新頁面，請前往 `Pages` > `Add Custom Page` 並輸入 `Page Title`。
2. 在頁面內容編輯器中，點擊 `<>` 按鈕切換至 HTML 原始碼檢視。
3. 將以下程式碼貼到留言應出現的位置，例如頁面最後一個段落之後：

[code-example-start config = {}; title = 'FastComments Podpage 程式碼'; code-example-end]

4. 點擊 `Save`。
5. 在您的網站上檢視該頁面，以確認留言小工具已顯示。

如果您已登入 FastComments，上述程式碼片段會包含您的租戶 ID。如果程式碼片段中的租戶 ID 為 `demo`，請登入並重新載入此頁面，或將 `demo` 替換為您的租戶 ID。

如果頁面編輯器中開啟了 `Draft Mode`，對現有頁面的變更將儲存為草稿。請點擊 `Publish` 使其對訪客可見。

該程式碼片段同時包含小工具渲染的元素以及載入它的腳本。無需在頁面的 `Custom Javascript Code` 欄位中新增任何內容，也無需在 `Design` > `Advanced Design` 中的全站 `Custom Code` 面板中新增任何內容。