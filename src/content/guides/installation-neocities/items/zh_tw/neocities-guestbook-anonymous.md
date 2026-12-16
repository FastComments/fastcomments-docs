預設情況下，小工具會在訪客發表第一則留言前要求提供電子郵件地址。對於留言板，可以關閉此功能，讓訪客只需輸入名稱即可簽名。

1. 開啟 [Widget Customization UI](https://fastcomments.com/auth/my-account/customize-widget) 並建立一條自訂規則。
2. 在 `URL ID` 欄位中輸入 `guestbook`。此規則隨後僅適用於 `urlId` 為 `guestbook` 的小工具。將該欄位留空即可將規則套用至所有頁面。
3. 在 `Anonymization` 下，啟用 `Allow Anonymous Comments`。電子郵件欄位將變為選填。
4. 若要移除電子郵件欄位，請同時啟用 `Hide Email Inputs`。
5. 儲存規則。

這些設定儲存在 FastComments 帳戶中，並非頁面上程式碼的一部分。

相關設定請參閱 [Allow Anonymous Commenting](/guide-customizations-and-configuration.html#allow-anon)、[Disable Email Inputs](/guide-customizations-and-configuration.html#disable-email-inputs) 與 [Disable The Unverified Label](/guide-customizations-and-configuration.html#disable-unverified-label)。