小工具的樣式與設定選項在[自訂說明文件](/guide-customizations-and-configuration.html)中有詳細說明。

使用 Next.js 函式庫時，設定選項會以 props 的形式傳遞給 `FastComments` 元件。使用 VanillaJS 腳本時，則是將選項加入傳遞給 `window.FastCommentsUI` 的物件中。許多選項也可以在您 FastComments 帳戶的小工具自訂頁面上，不需撰寫程式碼即可修改。

選項也可以來自 FastComments 區塊。例如，在區塊庫中新增至 `fastcomments` 區塊的布林欄位，會出現在 `FastCommentsBlock` 的 `block` prop 上，並可傳遞給小工具，例如對於技術名稱為 `readonly` 的欄位，可使用 `readonly={block.readonly}`。請參閱[防止新回覆並停用投票](/guide-customizations-and-configuration.html#readonly)。

若要將您網站的登入使用者顯示為留言作者，請使用 [FastComments 安全 SSO](/guide-customizations-and-configuration.html#sso-secure)。SSO 驗證雜湊是使用您的 FastComments API 密鑰計算的 HMAC-SHA256 雜湊，因此必須在伺服器端程式碼中產生，例如 Next.js 伺服器元件，然後傳遞給小工具。請勿在瀏覽器 JavaScript 中計算，也不要將 API 密鑰包含在用戶端程式碼中。