itslearning 应用会扩展课程的 **Add** 菜单，使用应用创建的资源可以添加到计划中。

#### 将 FastComments 添加到计划

1. 打开课程并点击计划的标题。如果计划不在课程首页上，请在 **Plans** 选项卡下查找。
2. 在 **Resources and activities** 部分，点击 **Add**。
3. 点击 **Show all** 以列出所有可用的资源类型。
4. 选择 **FastComments**。
5. 在计划的 **Visibility** 设置和资源的设置中，开启 **Visible for students**。

从课程的 **Resources** 选项卡（而不是从计划中）添加的资源不会被添加到计划中。

#### 会话标识

每个 FastComments 资源都有自己独立的评论会话，以 LTI 资源链接 ID 作为键。
#### 锁定公开访问（推荐）

默认情况下，FastComments 的评论数据是公开可读的。任何能够猜到会话 URL 或 API 端点的人都可以查看其评论，即使在 itslearning 之外也是如此。对于课程讨论，应将查看权限限制为从 itslearning 启动 FastComments 的用户。

打开您的 <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">widget customization page</a> 并创建一条启用 **Require SSO To View Comments** 的规则，然后将安全级别设置为 **Secure SSO**，这样会话只能通过签名的 LTI 启动来加载。

有关完整的操作步骤（包括如何将规则限定到单个域名或页面），请参阅 [Protecting Comment Threads With Single-Sign-On](/guide-customizations-and-configuration.html#sso-require-to-view-comments)。