#### 评论如何在您的课程中显示

一旦启用了 LTI 集成并安装了外部应用，FastComments 会根据您配置的放置位置自动工作：

#### 作业视图

如果启用了 **Assignment View**（作业视图）放置位置，评论会自动显示在课程中每个作业的下方。学生和教师在查看作业时会看到一个分层的评论区。无需对每个作业进行额外设置。

每个作业都有自己独立的评论线程。

#### 富文本编辑器按钮

如果启用了 **Editor Button**（编辑器按钮）放置位置，教师可以将 FastComments 添加到任何使用富文本编辑器的内容中：

1. 编辑一个**页面**、**测验**或**公告**。
2. 在富文本编辑器工具栏中，点击 **FastComments** 按钮。
3. 选择评论样式：**Comments**（评论）、**Collab Chat**（协作聊天）或 **Collab Chat + Comments**（协作聊天 + 评论）。对于协作聊天样式，请为阅读内容指定标题并粘贴其文本。参见[评论样式](#canvas-lms-commenting-styles)。
4. 点击 **Add**（添加）。FastComments 会嵌入到内容中。
5. 保存页面。

当学生查看该页面时，嵌入的 FastComments 会加载该页面独有的评论线程。

#### 模块

教师还可以将 FastComments 添加为模块项，这是布置协作聊天阅读内容的常用方式：

1. 打开课程的**模块**页面。
2. 点击模块上的 **+** 以添加项目，并选择 **External Tool**（外部工具）。
3. 在列表中点击 **FastComments**。
4. 选择评论样式，对于协作聊天，请为阅读内容指定标题并粘贴其文本。点击 **Add**（添加）。
5. 点击 **Add Item**（添加项目）。当您准备好让学生查看时，发布该项目。

Canvas 会根据阅读内容的标题显示模块项的页面标题。学生打开该项目即可看到阅读内容，协作聊天会附加在其上。

**FastComments 未显示在外部工具列表中？** 模块项放置位置于 2026 年 12 月添加。Canvas 在保存开发者密钥时会读取工具的放置位置，因此在此之前创建的密钥仅提供作业视图和编辑器按钮放置位置。Canvas 管理员可以通过打开 **Admin > Developer Keys**（管理 > 开发者密钥），编辑 FastComments 密钥并再次保存，让 Canvas 从您的 Configuration URL 重新加载配置来添加它。如果在此之前 FastComments 是通过动态注册安装的，请<a href="https://fastcomments.com/auth/my-account/help" target="_blank">联系我们</a>，我们将帮助您添加该放置位置。在此期间，编辑器按钮已提供所有评论样式。

#### 自动 SSO

在每个放置位置中，学生都会通过其 Canvas 账户自动登录。姓名、电子邮件和头像通过 LTI 启动同步，无需单独登录。

#### 锁定公开访问（推荐）

默认情况下，FastComments 评论数据是公开可读的。任何能够猜到评论线程 URL 或 API 端点的人都可以查看其评论，即使在 Canvas 之外也是如此。对于课程讨论，您几乎肯定希望将查看权限限制为仅限已注册的学生。

打开您的 <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">小部件自定义页面</a>，创建一个启用 **Require SSO To View Comments**（需要 SSO 才能查看评论）的规则，然后将安全级别设置为 **Secure SSO**（安全 SSO），这样评论线程只能通过经过签名的 LTI 启动加载。

完整操作步骤请参见[使用单点登录保护评论线程](/guide-customizations-and-configuration.html#sso-require-to-view-comments)，包括如何将规则范围限定为单个域名或页面。