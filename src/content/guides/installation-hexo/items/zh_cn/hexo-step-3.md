脚本在 Hexo 启动时加载。如果 `hexo server` 已经在运行，请先停止它并重新启动，以便加载 `scripts/fastcomments.js`：

[inline-code-attrs-start title = '启动本地服务器'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo server
[inline-code-end]

打开 `http://localhost:4000/` 上的一篇文章，检查评论组件是否出现在文章内容下方。

当评论组件按预期显示后，使用您常用的工作流程生成并部署站点，例如：

[inline-code-attrs-start title = '生成并部署'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo clean
hexo generate
hexo deploy
[inline-code-end]

`hexo clean` 会删除缓存文件和之前生成的文件，因此所有文章都会使用新脚本重新生成。