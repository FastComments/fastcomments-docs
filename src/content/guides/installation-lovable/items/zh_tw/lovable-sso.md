如果訪客登入您的 Lovable 應用程式，Secure SSO 讓他們可以使用應用程式帳號留言。此時 `CommentWidget` 元素還會收到一個 `sso` prop，其中包含關於該使用者的已簽署資料。其格式在 [Secure SSO 文件](/guide-customizations-and-configuration.html#sso-secure) 中有說明。

簽章是使用您的 [FastComments API secret](https://fastcomments.com/auth/my-account/api-secret) 建立的 HMAC-SHA256 雜湊值。它必須在伺服器端程式碼中建立：

- 較新的 Lovable 應用程式使用 TanStack Start，會以應用程式內的 server functions 執行伺服器端程式碼。
- 較舊的 React 與 Vite 應用程式則以 edge functions 執行伺服器端程式碼。

請勿將 API secret 放在元件中、任何其他在瀏覽器中執行的程式碼裡，或專案對話的訊息中。請在 Lovable 的 `More` → `Secrets` 中加入它。不要將它儲存在以 `VITE_` 開頭的變數中，因為 Lovable 會將這些值包含在瀏覽器程式碼中。

以名稱 `FASTCOMMENTS_API_SECRET` 加入 secret 之後，在專案對話中描述此功能：

[inline-code-attrs-start title = 'Secure SSO 的提示詞'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Add FastComments Secure SSO to the Comments component. Follow https://docs.fastcomments.com/guide-customizations-and-configuration.html#sso-secure

Create the SSO data in server code, for the user who is signed in on the server. Read the API secret from the project secret FASTCOMMENTS_API_SECRET. Return only userDataJSONBase64, verificationHash and timestamp to the browser. Never return the API secret.

Do not accept a user ID, email or name from the browser. Read them from the session on the server.

Pass the returned values to the comment widget in the sso prop. Create new SSO data each time the page is loaded, and do not store it.
[inline-code-end]

在發佈之前請檢視產生的程式碼。API secret 應只在伺服器端程式碼中讀取，而使用者應來自伺服器端的 session。一個會簽署由瀏覽器傳送之使用者詳細資訊的函式，會讓訪客能以其他使用者的身分留言。