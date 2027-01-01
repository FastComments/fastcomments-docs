小部件的样式和配置选项在[自定义文档](/guide-customizations-and-configuration.html)中进行了说明。

使用 Material for MkDocs 时，配置选项添加到 `docs/javascripts/fastcomments.js` 中的 `config` 对象。使用 `mkdocs` 和 `readthedocs` 主题时，它们添加到 `overrides/main.html` 中传递给 `window.FastCommentsUI` 的对象。

修改任一文件后，请重新构建并部署站点。