本指南介绍如何使用站点的自定义 JavaScript 设置，将 FastComments 实时评论组件添加到 Document360 知识库站点的文章中。

Document360 知识库站点是一个单页应用。当读者打开另一篇文章时，只有文章内容被替换，页面不会重新加载。本指南中的代码运行在 Document360 的 `articleload` 事件上，因此每篇文章都会显示自己的评论线程。

添加自定义 JavaScript 需要一个对知识库门户具有管理员级别访问权限的用户账户。

Document360 内置了 Disqus 和 Commento 评论系统的集成。如果其中之一已启用，请按照[步骤 1](#document360-turn-off-existing-comments) 中的说明将其关闭。

本指南需要一个 FastComments 账户。[你可以在此处创建账户。](https://fastcomments.com/auth/tenant-signup?packageId=flex)