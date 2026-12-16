樣式與小工具選項在[自訂說明文件](/guide-customizations-and-configuration.html)中有詳細說明。

在程式碼中設定的選項會放在傳遞給 `window.FastCommentsUI` 的物件中。不需要程式碼的選項可以在[小工具自訂介面](https://fastcomments.com/auth/my-account/customize-widget)中設定。

## 深色背景

小工具會偵測頁面的深色背景並切換為淺色文字。如果偵測結果與網站的設計不符，請在程式碼中設定 `hasDarkBackground`。請參閱[支援深色背景](/guide-customizations-and-configuration.html#has-dark-background)。

## 自訂 CSS

小工具是在 iframe 中呈現，因此 Neocities 網站的 CSS 檔案不會套用到它。請在小工具自訂介面的 `Custom CSS` 下新增小工具的樣式，或透過 `customCSS` 選項傳遞。請參閱[自訂樣式](/guide-customizations-and-configuration.html#custom-css)。

若要移除小工具的預設樣式並從空白基礎開始自行設計樣式，請參閱[停用所有預設樣式](/guide-customizations-and-configuration.html#no-styles)。