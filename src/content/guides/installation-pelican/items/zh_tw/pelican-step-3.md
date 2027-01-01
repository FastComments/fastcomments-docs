從專案的根資料夾產生網站並啟動本機伺服器：

[inline-code-attrs-start title = '預覽網站'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
pelican --autoreload --listen
[inline-code-end]

在 `http://localhost:8000/` 開啟一篇文章。小工具會顯示在文章下方。

`--autoreload` 選項會監看內容、設定檔與主題。它不會監看 `THEME_TEMPLATES_OVERRIDES` 中的資料夾，因此在編輯 `theme_overrides/article.html` 後請重新啟動該指令。

#### 開發與正式環境中的 SITEURL

使用 `pelican-quickstart` 建立的專案有兩個設定檔：

- `pelicanconf.py` 用於本機開發，並設定 `SITEURL = ""`。範本因此會省略 `url`，小工具會使用瀏覽器中頁面的網址。
- `publishconf.py` 用於已發布的網站。請在此檔案中將 `SITEURL` 設定為網站的位址，包含 `https://` 且結尾不加斜線。

[inline-code-attrs-start title = 'publishconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
SITEURL = "https://example.com"
[inline-code-end]

`publishconf.py` 會從 `pelicanconf.py` 匯入設定，因此不需要重複設定 `THEME_TEMPLATES_OVERRIDES`。

使用 `publishconf.py` 產生網站的正式版本，然後依照您平常的工作流程部署 `output` 資料夾：

[inline-code-attrs-start title = '產生正式網站'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
pelican content -s publishconf.py
[inline-code-end]

文章的 `urlId` 在兩個版本中皆相同，因此在本地預覽中發表的留言會加入已發布文章的討論串中。