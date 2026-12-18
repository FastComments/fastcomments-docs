FastComments 也支援 Canvas 中的 LTI 1.3 動態註冊。您無需手動建立 Developer Key 並複製 Client ID,Canvas 會自動為您註冊 FastComments,並透過註冊碼將其連結到您的 FastComments 帳戶。

#### 取得註冊碼

1. 前往 <a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">您的 FastComments LTI 1.3 設定頁面</a>。
2. 將 **Platform** 保持為 **Auto-detect**,然後點擊 **Generate URL**。
3. 記下出現的網址。註冊碼是網址的最後一部分。它會在您產生後 30 分鐘過期,且只能使用一次。

#### 在 Canvas 中註冊 FastComments

1. 以管理員身分登入 Canvas,前往 **Admin** > 您的帳戶 > **Apps** > **Manage**。
2. 點擊 **Install a New App**,選擇 **Dynamic Registration**,並輸入此 **Dynamic Registration URL**:

   ```
   https://fastcomments.com/lti/v1p3/register
   ```

3. Canvas 會開啟 FastComments 畫面,要求輸入註冊碼。貼上上一步驟的網址(或僅貼上網址末端的註冊碼),然後點擊 **Connect**。
4. 在 Canvas 中檢視該應用程式並完成安裝。FastComments 會請求 **Assignment View**、**Rich Content Editor** 和 **Link Selection**(課程模組項目)放置位置以及 **Public** 隱私層級,因此學生和教師的姓名、電子郵件和頭像將用於登入。

新的設定會顯示在 <a href="https://fastcomments.com/auth/my-account/canvas-lti-config" target="_blank">您的 FastComments Canvas LTI 頁面</a> 上,其啟動方式與使用 Developer Key 建立的設定相同。請繼續進行 [Add to a Course](#canvas-lms-add-to-course)。

如果註冊碼畫面顯示找不到註冊碼,表示它已過期或已被使用。請產生新的網址並再試一次。