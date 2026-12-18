1. 前往 <a href="https://fastcomments.com/auth/my-account/canvas-lti-config" target="_blank">您的 FastComments LTI 配置</a>。
2. 输入**配置名称**和您的**平台 URL**（例如 `https://yourschool.instructure.com`）。选择要启用的**放置位置**（Assignment View 和/或 Editor Button，默认均启用；将 FastComments 添加为模块项目始终可用）。点击**创建配置**。向导将进入第 2 步并显示您的**配置 URL**。
3. 在 Canvas 中，前往 **Admin > Developer Keys > + Developer Key > LTI Key**。将**方法**设置为 "Enter URL" 并粘贴配置 URL。保存密钥，然后将其**状态**设置为 **ON**，并在提示时点击 **Allow**。
4. 从 Canvas 的 Developer Keys 表中复制 **Client ID** 编号。回到 FastComments，将其粘贴到 **Client ID** 字段中，然后点击 **Save & Continue**。
5. 查看配置摘要，并点击 **Enable Integration** 以正式启用。
6. 在 Canvas 中安装外部应用（**Admin > Settings > Apps > + App > By Client ID**）。评论将自动显示在作业下方。教师可以通过富文本编辑器工具栏按钮将 FastComments 添加到页面、测验和公告中，或作为模块项目添加，每次可选择线程化评论或 Collab Chat 阅读。