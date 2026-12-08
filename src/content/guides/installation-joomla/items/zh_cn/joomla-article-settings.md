该插件在管理后台和前端的文章编辑器中添加了一个 **FastComments** 标签页。

<div class="screenshot white-bg">
    <div class="title">文章编辑器中的 FastComments 标签页</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-article-tab.webp" alt="文章编辑器中的 FastComments 标签页" />
</div>

| 设置 | 说明 |
|---|---|
| **Comments** | **Use plugin settings** 应用插件的分类规则。**Show** 和 **Hide** 会针对此文章覆盖这些规则。 |
| **Thread Identifier** | 留空则使用 `joomla-article-<id>`。设置一个值以使用不同的评论线程。 |

自定义 Thread Identifier 有两个用途：

- **保留已导入的评论线程。** 如果评论是从其他系统以不同的标识符（例如文章的旧 URL）导入的，请输入该标识符以在文章上显示已导入的评论。
- **在多篇文章之间共享评论线程。** 具有相同标识符的文章会显示相同的评论。当其中一篇文章被删除时，页面同步会保留共享的评论线程。