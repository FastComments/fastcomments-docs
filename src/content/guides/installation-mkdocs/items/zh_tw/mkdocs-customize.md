小工具的樣式與設定選項在[自訂說明文件](/guide-customizations-and-configuration.html)中有詳細說明。

使用 Material for MkDocs 時，設定選項會加入 `docs/javascripts/fastcomments.js` 中的 `config` 物件。使用 `mkdocs` 與 `readthedocs` 主題時，則會加入 `overrides/main.html` 中傳遞給 `window.FastCommentsUI` 的物件。

修改任一檔案後，請重新建置並部署網站。