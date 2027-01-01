在專案的根資料夾(即包含 `pelicanconf.py` 的資料夾)中,建立一個名為 `theme_overrides` 的資料夾。在其中建立一個名為 `article.html` 的檔案:

[inline-code-attrs-start title = '檔案位置'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  content/
  pelicanconf.py
  publishconf.py
  theme_overrides/
    article.html
[inline-code-end]

將該資料夾加入 `pelicanconf.py`:

[inline-code-attrs-start title = 'pelicanconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
THEME_TEMPLATES_OVERRIDES = ["theme_overrides"]
[inline-code-end]

此值必須是一個列表。Pelican 會先在列出的資料夾中搜尋範本,然後才搜尋主題的 `templates` 資料夾。

相對路徑是從執行 `pelican` 命令的資料夾解析的,因此請從專案的根資料夾執行該命令。