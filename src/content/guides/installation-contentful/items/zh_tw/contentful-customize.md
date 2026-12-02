小工具的樣式與設定選項在[自訂說明文件](/guide-customizations-and-configuration.html)中有詳細說明。

使用 Next.js 函式庫時，設定選項會以 `FastComments` 元件的 props 傳入。使用 VanillaJS 腳本時，則是加入到傳遞給 `window.FastCommentsUI` 的物件中。許多選項也可以在您 FastComments 帳戶的小工具自訂頁面上，不需撰寫程式碼即可修改。

若要將您網站的登入使用者顯示為留言作者，請使用 [FastComments Secure SSO](/guide-customizations-and-configuration.html#sso-secure)。SSO 驗證雜湊是以您的 FastComments API 密鑰計算的 HMAC-SHA256 雜湊，因此必須在伺服器端程式碼中產生，例如 Next.js 的伺服器元件，然後再傳遞給小工具。請勿在瀏覽器 JavaScript 中計算，也不要將 API 密鑰包含在用戶端程式碼中。