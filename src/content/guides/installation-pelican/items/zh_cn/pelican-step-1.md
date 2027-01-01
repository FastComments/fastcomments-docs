在项目的根目录(即包含 `pelicanconf.py` 的文件夹)中,创建一个名为 `theme_overrides` 的文件夹。在其中创建一个名为 `article.html` 的文件:

[inline-code-attrs-start title = '文件位置'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  content/
  pelicanconf.py
  publishconf.py
  theme_overrides/
    article.html
[inline-code-end]

将该文件夹添加到 `pelicanconf.py` 中:

[inline-code-attrs-start title = 'pelicanconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
THEME_TEMPLATES_OVERRIDES = ["theme_overrides"]
[inline-code-end]

该值必须是一个列表。Pelican 在搜索主题的 `templates` 文件夹之前,会先搜索所列出的文件夹中的模板。

相对路径是相对于运行 `pelican` 命令所在的文件夹解析的,因此请从项目的根目录运行该命令。