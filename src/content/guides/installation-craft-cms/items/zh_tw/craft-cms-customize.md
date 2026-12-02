小工具的樣式與行為可以調整以符合您的網站，您可以在 FastComments 小工具自訂頁面中進行設定，或是在程式碼片段的設定物件中加入選項。

如需可用的選項，請參閱[自訂說明文件](/guide-customizations-and-configuration.html)。

若要將已登入的 Craft 使用者顯示為留言作者，請使用 [FastComments Secure SSO](/guide-customizations-and-configuration.html#sso-secure)。SSO 驗證雜湊是使用您的 FastComments API 密鑰計算的 HMAC-SHA256 雜湊，因此必須在伺服器端的 PHP 程式碼中產生並傳遞至模板。請勿在瀏覽器 JavaScript 中計算，也不要在模板的輸出中暴露 API 密鑰。