Hexo 在初始化时会加载站点 `scripts` 文件夹中的每个 JavaScript 文件。

在您的 Hexo 站点的根文件夹（包含 `_config.yml` 的文件夹）中，如果不存在，请创建一个名为 `scripts` 的文件夹。在其中创建一个名为 `fastcomments.js` 的文件：

[inline-code-attrs-start title = '文件位置'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  _config.yml
  scripts/
    fastcomments.js
  source/
[inline-code-end]

请使用站点的 `scripts` 文件夹，而不是主题内的文件夹，这样在主题更新或替换时该文件仍会被保留。