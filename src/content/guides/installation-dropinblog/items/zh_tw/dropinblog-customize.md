樣式與小工具選項已在[自訂文件](/guide-customizations-and-configuration.html)中說明。

在程式碼中設定的選項，請放在 Smart Snippet 中 `window.fcConfigs` 物件內、`tenantId` 旁邊。不需要程式碼的選項，可以在[小工具自訂 UI](https://fastcomments.com/auth/my-account/customize-widget) 中設定，無需編輯程式碼片段。

## 深色背景

小工具會偵測頁面的深色背景並切換為淺色文字。如果偵測結果與部落格的設計不符，請在程式碼中設定 `hasDarkBackground`。請參閱[支援深色背景](/guide-customizations-and-configuration.html#has-dark-background)。

## 自訂 CSS

小工具是在 iframe 中呈現，因此 DropInBlog 的部落格設計設定以及您網站的 CSS 不會套用到它。請在小工具自訂 UI 的 `Custom CSS` 下新增小工具的樣式，或透過 `customCSS` 選項傳入。請參閱[自訂樣式](/guide-customizations-and-configuration.html#custom-css)。