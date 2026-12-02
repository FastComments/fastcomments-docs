HubSpot 部落格留言是在每個部落格的部落格設定中啟用或停用。在新增 FastComments 之前，請先將其關閉，以免文章顯示兩個留言表單。

1. 在您的 HubSpot 帳戶中，點擊頂部導覽列的設定圖示。
2. 在左側邊欄中，前往 `Content` > `Blog`。
3. 如果帳戶有多個部落格，請在 `Current view` 下拉選單中選擇該部落格。
4. 點擊 `Comments` 分頁。
5. 關閉 `Turn on commenting` 開關。
6. 點擊 `Save`。

編輯部落格設定需要 HubSpot 中的網站設定（Website settings）權限。

HubSpot 部落格文章範本會在 `{% if group.allow_comments %}` 區塊內輸出原生留言模組，因此一旦關閉部落格的留言功能，原生留言表單就不會再顯示。