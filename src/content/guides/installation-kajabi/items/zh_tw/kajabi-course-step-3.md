在範本編輯器中開啟 Lesson 頁面後：

1. 在左側邊欄中，選擇 `Lesson Body` 區段。
2. 點擊 `Add Content`，並選擇 `Code` 作為內容類型。
3. 將以下程式碼貼到 Code 區塊中。
4. 點擊 `Save`。

[code-example-start config = {}; title = 'Kajabi 留言程式碼'; isFunctional = false; code-example-end]

如果程式碼片段中包含 `tenantId: 'demo'`，表示您尚未登入 FastComments。請登入後重新複製程式碼片段，或將 `demo` 替換為您的租戶 ID。

此程式碼會顯示在課程的每個課程頁面上。當未設定 `urlId` 時，小工具會使用目前頁面的網址作為討論串識別碼，因此每個課程都有獨立的留言討論串。