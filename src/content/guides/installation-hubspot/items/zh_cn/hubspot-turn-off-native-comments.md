HubSpot 博客评论是在博客设置中按博客启用或禁用的。在添加 FastComments 之前请先将其关闭，以免文章显示两个评论表单。

1. 在您的 HubSpot 账户中，点击顶部导航栏中的设置图标。
2. 在左侧边栏中，前往 `Content` > `Blog`。
3. 如果账户中有多个博客，请在 `Current view` 下拉菜单中选择该博客。
4. 点击 `Comments` 选项卡。
5. 关闭 `Turn on commenting` 开关。
6. 点击 `Save`。

编辑博客设置需要 HubSpot 中的网站设置（Website settings）权限。

HubSpot 博客文章模板会在 `{% if group.allow_comments %}` 代码块内输出原生评论模块，因此一旦为博客关闭评论功能，原生评论表单将不再渲染。