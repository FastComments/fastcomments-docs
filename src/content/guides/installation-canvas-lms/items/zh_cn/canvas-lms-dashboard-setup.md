#### 导航到 LTI 配置

前往 <a href="https://fastcomments.com/auth/my-account/canvas-lti-config" target="_blank">您的 FastComments LTI 配置</a>。

设置页面使用引导式向导，逐步指导您完成每个步骤。您将从 **步骤 1：创建** 开始。

#### 创建新的 LTI 配置

填写以下字段：

- **配置名称** - 用于标识此配置的可选标签（如果您连接多个 Canvas 实例，则很有用）。
- **平台 URL** - 您的 Canvas 实例 URL（例如 `https://yourschool.instructure.com`）。此字段为必填项。

#### 选择放置位置

在平台 URL 下方，您可以选择 FastComments 在 Canvas 课程中显示的位置。两种放置位置默认均已启用：

- **作业视图** - 评论自动显示在作业下方。
- **富文本编辑器按钮** - 教师可以使用富文本编辑器中的工具栏按钮，将 FastComments 嵌入到页面、测验和公告中。

您可以启用其中一个或两者。至少必须启用一个放置位置。

FastComments 也始终可以作为模块项目使用（**模块 > + > 外部工具**），教师通常通过这种方式添加 Collab Chat 阅读。请参阅[评论样式](#canvas-lms-commenting-styles)。

点击 **创建配置**。

#### 复制配置 URL

创建配置后，向导将进入 **步骤 2：连接**。页面顶部会显示一个醒目的 **配置 URL**，并带有 **复制** 按钮。

复制此 URL。在下一步中，您将需要它来在 Canvas 中创建开发者密钥。

该页面还显示了在 Canvas 中需要执行的操作的编号说明，以及用于输入 **Client ID** 和可选 **Deployment ID** 的字段（一旦您获得它们）。