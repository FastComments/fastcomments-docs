這些步驟適用於 Softr Classic 應用程式。

1. 在 Softr Studio 中開啟應用程式，並前往應該有留言的頁面。
2. 新增一個區塊，選擇 `Static`，然後選擇 `Custom code`。
3. 開啟區塊設定並貼上以下程式碼：

[code-example-start config = {}; title = 'FastComments Softr 程式碼'; code-example-end]

如果您已登入 FastComments，上面的程式碼片段會包含您的租戶 ID。如果程式碼片段中的租戶 ID 是 `demo`，請登入並重新載入此頁面，或將 `demo` 替換為您的租戶 ID。

點擊 `Preview` 檢查頁面，然後發布應用程式。

小工具會透過頁面 URL 識別留言串，因此相同的程式碼可以新增到多個靜態頁面，而每個頁面都有自己獨立的留言串。對於包含 Item Details 區塊的頁面，請改用 [item details](#softr-item-details) 程式碼。