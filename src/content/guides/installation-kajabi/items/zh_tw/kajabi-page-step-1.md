Kajabi 網站頁面與登陸頁面支援自訂程式碼區塊。當程式碼以 `<script>` 標籤包裝時，Kajabi 會在此區塊中執行 JavaScript，而 FastComments 程式碼片段已包含此標籤。

1. 從儀表板開啟 `Website` 分頁，並在頁面編輯器中開啟該頁面。登陸頁面列於 `Website` > `Landing Pages` 之下。
2. 開啟希望留言顯示的區塊，然後點擊 `Add block`。
3. 選擇 `Custom Code`。
4. 將以下程式碼貼入 `Code` 欄位。
5. 儲存頁面。

[code-example-start config = {}; title = 'Kajabi 頁面留言程式碼'; isFunctional = false; code-example-end]

每個頁面都會擁有自己的留言串，並以頁面網址作為識別。

請勿將程式碼片段貼入頁面 `Settings` 分頁中的 `Custom Code` 區域。Kajabi 不接受該欄位中的 `<script>` 標籤。