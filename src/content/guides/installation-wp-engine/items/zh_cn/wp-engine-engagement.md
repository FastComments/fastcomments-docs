该小部件将其请求发送到 FastComments 服务器，因此评论活动不会出现在 WP Engine 网站的流量统计或访问日志中。这些数据会在您的 FastComments 账户中报告。

#### 衡量评论活动

[Analytics 页面](https://fastcomments.com/auth/my-account/analytics) 会为该账户报告以下内容：

- `Users Online`：当前正在浏览包含该小部件的页面的访客数量。此数值是实时的。
- `Top Pages`：评论最多的页面。`Sort by users online` 则按当前访客数量对列表排序。
- `Page Loads`：包含该小部件的页面每天被打开的次数。
- `Comments Left`：每天发布的所有评论，包括未审核的评论和垃圾评论。
- `Votes Left`：每天对评论的投票。
- `Accounts Created`：每天首次在该网站评论的评论者，以及新的 SSO 用户。

每日指标最多延迟一分钟。请参阅 [Site Analytics](/guide-analytics.html#analytics-site)。

将 `Comments Left` 与 `Page Loads` 进行比较，可以得出文章浏览量中产生评论的比例。

发送给管理员和版主的摘要邮件还包括该时间段内的新评论数、已审核评论数、垃圾评论数和新用户数。

#### 在网站上展示活动

该插件会将文章列表中每篇文章旁显示的 WordPress 评论数替换为来自 FastComments 的评论数。这些评论数在页面加载后通过每个页面一次请求来加载，因此缓存的归档页面也能显示当前的评论数。

有三个小部件列出整个网站的活动。每个小部件都可以通过短代码使用，也可以在 `Appearance > Widgets` 下作为小部件使用：

- `[fastcomments_recent_comments]` 列出最新的评论。请参阅 [Recent Comments Widget](/guide-installation-wordpress.html#wordpress-recent-comments-widget)。
- `[fastcomments_recent_discussions]` 列出有最新评论活动的文章。请参阅 [Recent Discussions Widget](/guide-installation-wordpress.html#wordpress-recent-discussions-widget)。
- `[fastcomments_top_pages]` 列出评论最多的文章。请参阅 [Top Pages Widget](/guide-installation-wordpress.html#wordpress-top-pages-widget)。

这些小部件在浏览器中加载其内容，因此它们在从 WP Engine 页面缓存提供的页面上也能显示当前数据。

#### 让评论者回访

当有人回复评论者的评论或提及他们时，FastComments 会通过电子邮件通知评论者。评论者还可以订阅某篇文章，并立即、按小时摘要或按每日摘要接收新评论。已登录的评论者可以在小部件中的铃铛图标下查看通知。请参阅 [Notifications](/guide-notifications.html)。

通知邮件由 FastComments 发送，不使用 WordPress 网站的电子邮件配置。

对于已打开该文章的访客，新评论、投票和回复会实时显示，无需重新加载页面。

#### 减少评论步骤

当插件的 SSO 选项启用后，已登录 WordPress 的访客可以使用其 WordPress 账户评论，无需创建单独的账户。SSO 在 FastComments 插件页面的 `SSO Settings` 下启用。请参阅 [Membership-Only Sites (SSO)](/guide-installation-wordpress.html#wordpress-membership-sites) 以及本指南 Page Cache 部分中关于已登录用户的说明。

#### 投票

在小部件自定义设置中开启 `Enable Polls` 后，评论工具栏中会添加一个投票按钮。投票结果会对所有正在查看该文章的人实时更新。请参阅 [Polls documentation](/guide-polls.html)。