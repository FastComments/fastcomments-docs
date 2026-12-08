这是 Joomla 说明的“太长不看”版本。

1. 从[最新发布版本](https://github.com/FastComments/fastcomments-joomla/releases/latest)下载 `pkg_fastcomments-<version>.zip`。
2. 在 Joomla 管理后台，进入 `System > Install > Extensions` 并上传该 ZIP 文件。
3. 按照确认消息中的链接进入插件设置。插件在安装时即已启用。
4. 输入您在 [Settings > API/SSO](https://fastcomments.com/auth/my-account/api)（[EU](https://eu.fastcomments.com/auth/my-account/api)）中的 Tenant ID 并保存。
5. 打开您网站上的任意文章。评论将显示在内容下方。

若要让 Joomla 用户登录到评论系统，还需输入您的 API Secret 并将 **SSO Mode** 设置为 **Secure**。该软件包还会安装四个模块（Widget、Recent Comments、Recent Discussions 和 Top Pages），您可以将它们放置在模板的任意位置。

源代码和发布版本位于 [github.com/FastComments/fastcomments-joomla](https://github.com/FastComments/fastcomments-joomla)。