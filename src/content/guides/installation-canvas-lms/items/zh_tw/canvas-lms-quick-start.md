1. 前往 <a href="https://fastcomments.com/auth/my-account/canvas-lti-config" target="_blank">您的 FastComments LTI 設定</a>。
2. 輸入 **Configuration Name** 和您的 **Platform URL**（例如 `https://yourschool.instructure.com`）。選擇要啟用的 **Placements**（Assignment View 和/或 Editor Button，預設皆為開啟；將 FastComments 新增為模組項目始終可用）。點擊 **Create Configuration**。精靈會進入步驟 2 並顯示您的 **Configuration URL**。
3. 在 Canvas 中，前往 **Admin > Developer Keys > + Developer Key > LTI Key**。將 **Method** 設定為「Enter URL」並貼上 Configuration URL。儲存金鑰，然後將其 **State** 設定為 **ON**，並在提示時點擊 **Allow**。
4. 從 Canvas 的 Developer Keys 表格中複製 **Client ID** 號碼。回到 FastComments，將其貼入 **Client ID** 欄位並點擊 **Save & Continue**。
5. 檢視設定摘要並點擊 **Enable Integration** 以正式啟用。
6. 在 Canvas 中安裝 External App（**Admin > Settings > Apps > + App > By Client ID**）。留言將自動顯示在作業下方。教師可以透過 Rich Content Editor 工具列按鈕將 FastComments 新增至 Pages、Quizzes 和 Announcements，或作為模組項目新增，並可選擇討論串留言或每次閱讀的 Collab Chat。