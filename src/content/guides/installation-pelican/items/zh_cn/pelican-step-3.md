在项目根目录下生成站点并启动本地服务器：

[inline-code-attrs-start title = '预览站点'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
pelican --autoreload --listen
[inline-code-end]

在 `http://localhost:8000/` 打开一篇文章。评论组件会显示在文章下方。

`--autoreload` 选项会监视内容、设置文件和主题。它不会监视 `THEME_TEMPLATES_OVERRIDES` 中的文件夹，因此在编辑 `theme_overrides/article.html` 后需要重新启动该命令。

#### 开发与生产环境中的 SITEURL

使用 `pelican-quickstart` 创建的项目有两个设置文件：

- `pelicanconf.py` 用于本地开发，其中设置了 `SITEURL = ""`。此时模板会省略 `url`，评论组件将使用浏览器中页面的地址。
- `publishconf.py` 用于已发布的站点。在此文件中将 `SITEURL` 设置为站点地址，包含 `https://` 且末尾不带斜杠。

[inline-code-attrs-start title = 'publishconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
SITEURL = "https://example.com"
[inline-code-end]

`publishconf.py` 会从 `pelicanconf.py` 导入设置，因此无需重复设置 `THEME_TEMPLATES_OVERRIDES`。

使用 `publishconf.py` 生成生产版本的站点，然后按照你常用的工作流程部署 `output` 文件夹：

[inline-code-attrs-start title = '生成生产站点'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
pelican content -s publishconf.py
[inline-code-end]

文章的 `urlId` 在两个版本中是相同的，因此在本地预览中发布的评论会被添加到已发布文章的评论线程中。