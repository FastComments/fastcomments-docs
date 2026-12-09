评论在 FastComments 的 [Moderate Comments](https://fastcomments.com/auth/my-account/moderate-comments) 页面进行审核，而不是在 WordPress 管理后台的 `Comments` 界面。WordPress 管理后台中的 FastComments 插件页面会链接到该页面。完整参考请见 [审核指南](/guide-moderation.html)。

#### 选择审核的严格程度

需要审核的评论数量取决于 [Comment Moderation Settings](https://fastcomments.com/auth/my-account/moderate-comments/settings) 页面上的批准设置：

- `Automatically Approve Comments` 会在评论发布后立即显示，除非被检测为垃圾评论。关闭此设置后，每条评论都会被隐藏，直到审核员批准。
- `Only Auto Approve For Approved Users` 仅要求批准评论者的第一条评论。当他们的某条评论被批准后，其后续评论将无需审核直接显示。
- `Only Auto Approve Verified Comments` 仅要求批准来自尚未验证电子邮箱地址的评论者的评论。
- `Automatically Un-Approve Flagged Comments` 会在评论被您设定数量的读者举报后将其隐藏，这样读者可以在审核员看到之前移除一条评论。

这些设置在 [批准的工作原理](/guide-moderation.html#moderation-approvals) 和 [举报](/guide-moderation.html#flagging) 中有详细说明。

#### 处理审核队列

- 批量操作可以批准、删除、标记为垃圾评论或标记为已审核所有选中的评论。`Select All` 可以扩展到匹配当前筛选条件的所有评论，而不仅仅是当前页面上的评论。请参阅 [批量操作](/guide-moderation.html#bulk-actions)。
- 可以从评论者的任意一条评论出发，通过电子邮箱地址或 IP 地址封禁该评论者，可以是永久封禁或影子封禁。请参阅 [封禁用户](/guide-moderation.html#banning-users)。
- 审核页面提供 [键盘快捷键](/guide-moderation.html#keyboard-shortcuts)、[筛选器](/guide-moderation.html#filters) 和 [搜索](/guide-moderation.html#search) 功能。
- 脏话会通过一个可编辑的词语黑名单自动遮蔽。请参阅 [遮蔽脏话](/guide-moderation.html#profanity-mask)。

审核操作会立即对已打开该页面的访客生效。无需清除 Pagely 缓存，因为评论不属于缓存的 HTML 的一部分。

#### 通过电子邮件审核

管理员和审核员可以按每日、每周或每月接收摘要邮件。摘要中列出三条最近需要审核的评论。每条评论都带有批准、标记为垃圾评论或打开回复的链接，无需先登录。频率可在 [Edit Notifications](https://fastcomments.com/auth/my-account/edit-notifications) 页面设置。请参阅 [通过电子邮件审核](/guide-moderation.html#moderation-via-email)。

这些邮件由 FastComments 发送，不使用 WordPress 网站的电子邮件配置。

#### 从文章页面审核

已登录的审核员可以直接在文章的评论线程中对评论进行操作：置顶、编辑、删除、删除并封禁评论者、批准或隐藏、标记为垃圾评论或非垃圾评论。评论区域顶部菜单中的 `Close Thread` 可以停止该文章的新评论。请参阅 [来自评论组件的审核操作](/guide-moderation.html#comment-actions-from-comment-widget)。

在 WordPress 编辑器中关闭 `Allow comments` 的文章会以只读方式显示其现有评论。

#### 分担审核工作

- 审核员通过姓名和电子邮箱地址在 [Comment Moderators](https://fastcomments.com/auth/my-account/moderate-comments/moderators) 页面添加。他们不需要在 Pagely 网站上拥有 WordPress 账户。请参阅 [添加审核员](/guide-moderation.html#moderators-adding)。
- 当插件的 SSO 选项启用时，WordPress 用户会使用其 WordPress 账户登录评论组件。请将您的 WordPress 管理员添加到 [Users & Administrators](https://fastcomments.com/auth/my-account/users)，并将审核员使用相同的电子邮箱地址添加到 Comment Moderators。
- 审核员页面会显示每位审核员批准、审核、删除、编辑和标记为垃圾评论的评论数量，以及封禁的用户数量。请参阅 [审核员统计](/guide-moderation.html#moderator-stats)。
- [审核组](/guide-moderation.html#moderation-groups) 可以限制审核员可以看到哪些评论。

#### 自动化与托管审核

[AI Agents](/guide-ai-agents.html) 可以响应诸如新评论或举报阈值等事件，并能够标记垃圾评论、封禁用户和撰写回复。每个智能体最初处于试运行模式，在该模式下它会记录将要执行的操作而不实际执行。

[Human Moderation Services](/guide-moderation.html#human-moderation-services) 是由 FastComments 审核员按照您的准则对您的审核队列进行的托管审核。