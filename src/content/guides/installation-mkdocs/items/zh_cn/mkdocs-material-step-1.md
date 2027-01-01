在项目的根目录（即包含 `mkdocs.yml` 的文件夹）中，创建以下文件夹和空文件：

[inline-code-attrs-start title = '文件位置'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  mkdocs.yml
  docs/
    index.md
    javascripts/
      fastcomments.js
  overrides/
    partials/
      comments.html
[inline-code-end]

将以下设置添加到 `mkdocs.yml` 中：

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
site_url: https://example.com/

theme:
  name: material
  custom_dir: overrides

extra_javascript:
  - javascripts/fastcomments.js
[inline-code-end]

将这些设置与文件中已有的设置合并。如果 `custom_dir` 已经设置，请使用现有的文件夹而不是 `overrides`。

- `site_url` 是网站发布的地址。MkDocs 使用它来生成每个页面的完整 URL，FastComments 则将其用于通知邮件和审核页面中的链接。即时加载（`navigation.instant`）也需要此设置。
- `custom_dir` 是包含模板覆盖文件的文件夹。其中的文件会替换主题中相同路径的文件。
- `extra_javascript` 的路径是相对于 `docs` 文件夹的。