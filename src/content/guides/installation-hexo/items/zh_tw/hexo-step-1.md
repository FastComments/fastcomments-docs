Hexo 在初始化時會載入網站 `scripts` 資料夾中的每個 JavaScript 檔案。

在您的 Hexo 網站根資料夾(包含 `_config.yml` 的資料夾)中,如果不存在名為 `scripts` 的資料夾,請建立一個。在其中建立一個名為 `fastcomments.js` 的檔案:

[inline-code-attrs-start title = '檔案位置'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  _config.yml
  scripts/
    fastcomments.js
  source/
[inline-code-end]

請使用網站的 `scripts` 資料夾,而不是主題內的資料夾,這樣在主題更新或替換時檔案才會保留。