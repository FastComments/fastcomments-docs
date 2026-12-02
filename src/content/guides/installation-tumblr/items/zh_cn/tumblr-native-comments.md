Tumblr 评论与 FastComments 评论是相互独立的。Tumblr 用户通过仪表盘或移动应用对文章进行评论，这些评论会与点赞和转发一起显示在文章的笔记中。在 FastComments 组件中留下的评论不会出现在 Tumblr 笔记中，Tumblr 的评论也不会出现在 FastComments 组件中。

Tumblr 没有提供关闭评论的设置。博客设置左侧的 `Comments` 设置用于限制谁可以评论。最严格的级别仅允许你关注的博客进行评论。

主题通过 `{PostNotes}` 变量在文章永久链接页面上显示笔记，该变量通常位于 `{block:PostNotes}` 块内。从主题 HTML 中移除该块后，博客上将不再显示笔记（包括 Tumblr 评论）。笔记在 Tumblr 仪表盘和移动应用中仍然可见。