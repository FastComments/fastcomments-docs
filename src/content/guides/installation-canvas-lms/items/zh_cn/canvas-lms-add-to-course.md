#### 评论如何在您的课程中显示

一旦启用了 LTI 集成并安装了外部应用（External App），FastComments 会根据您配置的放置位置自动运行：

#### 作业视图（Assignment View）

如果启用了 **Assignment View** 放置位置，评论会自动显示在课程中每个作业的下方。学生和教师在查看作业时会看到一个线程化的评论区。无需对每个作业进行额外设置。

每个作业都有自己独立的评论线程。

#### 富文本编辑器按钮（Rich Content Editor Button）

如果启用了 **Editor Button** 放置位置，教师可以将 FastComments 添加到任何使用富文本编辑器的内容中：

1. 编辑一个 **Page**（页面）、**Quiz**（测验）或 **Announcement**（公告）。
2. 在富文本编辑器工具栏中，点击 **FastComments** 按钮。
3. 选择评论样式：**Comments**（评论）、**Collab Chat**（协作聊天）或 **Collab Chat + Comments**（协作聊天 + 评论）。对于 Collab Chat 样式，请为阅读材料输入标题并粘贴其文本。参见 [评论样式](#canvas-lms-commenting-styles)。
4. 点击 **Add**（添加）。FastComments 将嵌入到内容中。
5. 保存页面。

当学生查看该页面时，嵌入的 FastComments 会加载一个该页面独有的线程。

**看到的是 FastComments 链接而不是嵌入内容？** 在 2026 年 12 月之前，编辑器按钮插入的是指向讨论的链接，而不是嵌入它。这些链接仍然有效：学生可以通过它们打开讨论。要将其嵌入到页面中，请使用编辑器按钮重新添加 FastComments。嵌入的线程是一个新线程，因此如果旧链接已有学生仍应能找到的讨论，请保留旧链接。

#### 模块（Modules）

教师还可以将 FastComments 添加为模块项目，这是布置 Collab Chat 阅读材料的常用方式：

1. 打开课程的 **Modules**（模块）页面。
2. 点击模块上的 **+** 以添加项目，并选择 **External Tool**（外部工具）。
3. 在列表中点击 **FastComments**。
4. 选择评论样式，对于 Collab Chat，请为阅读材料输入标题并粘贴其文本。点击 **Add**（添加）。
5. 点击 **Add Item**（添加项目）。当您准备好让学生看到时，发布该项目。

Canvas 会根据阅读材料的标题显示模块项目的页面标题。学生打开该项目即可看到阅读材料，Collab Chat 会附加在其上。

**FastComments 没有列在 External Tool 下？** 模块项目放置位置是在 2026 年 12 月添加的。Canvas 在保存 Developer Key 时会读取工具的放置位置，因此在此之前创建的密钥只提供 Assignment View 和 Editor Button 放置位置。Canvas 管理员可以通过打开 **Admin > Developer Keys**，编辑 FastComments 密钥并再次保存，让 Canvas 从您的 Configuration URL 重新加载配置来添加它。如果 FastComments 是在此之前通过动态注册（Dynamic Registration）安装的，请<a href="https://fastcomments.com/auth/my-account/help" target="_blank">联系我们</a>，我们将帮助您添加该放置位置。在此期间，Editor Button 已经提供所有评论样式。

#### 自动 SSO

在每个放置位置中，学生都会通过其 Canvas 账户自动登录。姓名、电子邮件和头像通过 LTI 启动同步，无需单独登录。

#### 锁定公开访问（推荐）

默认情况下，FastComments 评论数据是公开可读的。任何能够猜到线程 URL 或 API 端点的人都可以查看其评论，即使在 Canvas 之外也是如此。对于课程讨论，您几乎肯定希望将查看权限限制为仅限已选课的学生。

打开您的 <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">widget customization page</a>，创建一个启用了 **Require SSO To View Comments** 的规则，然后将安全级别设置为 **Secure SSO**，这样线程只能通过经过签名的 LTI 启动加载。

完整操作步骤请参见 [使用单点登录保护评论线程](/guide-customizations-and-configuration.html#sso-require-to-view-comments)，包括如何将规则限定到单个域或页面。