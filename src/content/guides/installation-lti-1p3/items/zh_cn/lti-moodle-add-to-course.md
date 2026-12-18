本指南介绍在站点管理员注册该工具并将其设置为显示在活动选择器中之后，如何将 FastComments 添加到 Moodle 4.x 课程中。如果 FastComments 尚未注册，请先参阅 Moodle 注册指南。

#### 以编辑模式打开课程

1. 以该课程的编辑教师（Editing Teacher，或更高角色）身份登录 Moodle。
2. 打开课程。
3. 使用课程页眉右上角的开关打开**编辑模式（Edit mode）**。

Moodle 4.x 用全屏活动选择器对话框取代了 3.x 使用的旧版“添加活动或资源”下拉菜单。Moodle 4.5 保留了相同的选择器，但在顶部增加了星标/收藏行，因此只需将 FastComments 固定一次，就能在后续章节中更快地找到它。

#### 添加 FastComments 活动

1. 滚动到讨论所属的课程章节（主题或周）。
2. 点击该章节底部的**添加活动或资源（Add an activity or resource）**。
3. 在选择器对话框中，选择 **FastComments**。如果没有看到，请跳转到下方的注意事项部分。

活动设置表单会打开。需要注意的字段：

- **活动名称（Activity name）**（必填）。显示在课程页面和成绩册中。例如：`Week 3 Discussion`。
- **活动描述（Activity description）**。可选的介绍文本，显示在评论线程上方。
- **在课程页面上显示描述（Show description on course page）**。如果希望无需点击进入活动即可看到描述，请勾选此项。
- **预配置工具（Preconfigured tool）**。设置为 `FastComments`（从选择器启动时会自动选中）。请勿更改。
- **启动容器（Launch container）**。设置为**新窗口（New window）**。原因请参阅注意事项部分，了解为什么“同一窗口”在某些 Moodle 部署中会出问题。
- **工具 URL（Tool URL）**、**公钥（Public key）**、**共享密钥（Shared secret）**、**自定义参数（Custom parameters）**。留空。动态注册已在站点级别处理了这些内容。

滚动到底部并点击**保存并返回课程（Save and return to course）**（或**保存并显示（Save and display）**以立即打开活动）。

该活动会作为一行出现在章节中，并带有 FastComments 图标。学生点击该行即可打开评论线程。

#### 使用编辑器内嵌 FastComments

要在页面（Page）、图书（Book）章节、课程（Lesson）或任何其他使用 Atto 或 TinyMCE 编辑器的资源中嵌入线程：

1. 以编辑模式打开该资源。
2. 将光标放置在线程应出现的位置。
3. 在编辑器工具栏中，点击 **LTI** / **外部工具（External tool）**按钮。在 Atto 中，它标记为“Insert LTI Advantage content”。在 TinyMCE（Moodle 4.3+ 中的默认编辑器）中，它位于**更多（More）**菜单下的**外部工具（External tools）**中。
4. 从工具列表中选择 **FastComments**。
5. FastComments 会询问评论样式。保留**评论（Comments）**以创建评论线程，或选择**协作聊天（Collab Chat）**（或**协作聊天 + 评论（Collab Chat + Comments）**）并粘贴一段阅读材料，供学生划重点并在线讨论。点击**添加（Add）**。请参阅[评论样式](#lti-commenting-styles)。
6. 编辑器会插入一个 LTI 占位符块。保存该资源。

每个嵌入实例都是一个独立的线程，以深层链接内容项 ID 为键，因此一个包含三个 FastComments 嵌入的页面会拥有三个独立的线程。

#### 限制访问与分组设置

标准的 Moodle 活动设置同样适用于 FastComments 活动：

- **通用模块设置（Common module settings）** > **分组模式（Group mode）**。将其设置为**分离分组（Separate groups）**或**可见分组（Visible groups）**本身并不会将 FastComments 拆分为按组划分的线程。Moodle 的分组模式仅过滤成绩册和成员列表。要为每个分组运行独立的线程，请为每个分组添加一个 FastComments 活动，并使用**限制访问（Restrict access）**来限定各自的范围。
- **限制访问（Restrict access）** > **添加限制（Add restriction）**。支持标准的 Moodle 条件：**日期（Date）**、**成绩（Grade）**、**分组（Group）**、**分组集（Grouping）**、**用户资料（User profile）**以及嵌套的限制集。使用**分组（Group）**可将 FastComments 活动锁定到单个分组。
- **活动完成（Activity completion）**。如果需要完成情况跟踪，请设置为**学生必须查看此活动才能完成（Students must view this activity to complete it）**。除启动之外，FastComments 目前不会向 Moodle 报告完成事件。

#### 角色映射

FastComments 会读取 Moodle 在每次启动时发送的 LTI `roles` 声明，并按以下方式进行映射：

- Moodle **管理员（Manager）**或**站点管理员（Site administrator）** -> FastComments **admin**
- Moodle **编辑教师（Editing teacher）**或**非编辑教师（Non-editing teacher）** -> FastComments **moderator**
- Moodle **学生（Student）** -> FastComments **commenter**
- Moodle **访客（Guest）** -> 只读

管理员可以删除任何评论、封禁用户以及编辑线程设置。版主可以删除和批准其启动进入的线程内的评论。自定义 Moodle 角色会继承其克隆自的原型角色的映射。

#### 学生看到的内容

学生点击 FastComments 活动（或滚动到页面或图书中的嵌入块）。Moodle 通过 LTI 启动将其身份发送给 FastComments：

- 无需登录界面。FastComments 使用其 Moodle 账户为他们登录。
- 其显示名称、电子邮件和头像来自 Moodle。
- 线程的范围限定为 `(Moodle site, course, resource link ID)`，因此复制到另一个课程的同一活动会获得一个全新的线程。
- 嵌套回复、投票和通知的工作方式与独立的 FastComments 线程相同。

#### 锁定公开访问（推荐）

默认情况下，FastComments 评论数据是公开可读的。任何能够猜到线程 URL 或 API 端点的人都可以查看其评论，即使是在 Moodle 之外。对于课程讨论，你几乎肯定希望将查看权限限制为仅限已选课的学生。

打开你的 <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">widget customization page</a>，创建一条启用了**需要 SSO 才能查看评论（Require SSO To View Comments）**的规则，然后将安全级别设置为**安全 SSO（Secure SSO）**，这样线程就只能通过经过签名的 LTI 启动来加载。

完整操作步骤请参阅[使用单点登录保护评论线程](/guide-customizations-and-configuration.html#sso-require-to-view-comments)，包括如何将规则限定到单个域名或页面。

#### Moodle 注意事项

**活动选择器中缺少 FastComments。** 站点管理员注册了该工具，但没有将**工具配置使用方式（Tool configuration usage）**设置为**显示在活动选择器中并作为预配置工具（Show in activity chooser and as a preconfigured tool）**。修复方法：前往**站点管理（Site administration）** > **插件（Plugins）** > **活动模块（Activity modules）** > **外部工具（External tool）** > **管理工具（Manage tools）** > FastComments 卡片上的齿轮图标。

**设置为“同一窗口”时启动失败或显示空白框架。** Moodle 的会话 Cookie 默认使用 `SameSite=Lax`，某些浏览器会在 LTI 1.3 用于从 FastComments 返回的跨站点 POST 请求中剥离这些 Cookie。请将活动的**启动容器（Launch container）**设置为**新窗口（New window）**。对于页面或图书中嵌入的 FastComments，这是硬性要求，因为编辑器嵌入的启动路径总是会弹出新窗口。

**`iss` 声明是 Moodle 站点 URL，而不是租户 ID。** FastComments 使用 Moodle 站点 URL（`wwwroot` 配置值）作为 LTI 签发者。如果你的 Moodle 实例迁移到新域名或更改了 `wwwroot`，现有的 FastComments 线程仍与旧的签发者绑定，将无法匹配新的启动。请针对新 URL 重新注册该工具，如有需要，通过 FastComments 管理后台迁移线程。

**活动备份与恢复。** 备份课程并将其恢复到新课程会创建新的资源链接 ID，因此恢复后的 FastComments 活动将以空线程开始。原课程保留原始线程。这是预期行为，不是 bug。

**Moodle 4.5 TinyMCE 默认设置。** Moodle 4.5 在全新安装中默认使用 TinyMCE 作为默认编辑器。外部工具按钮位于**更多（More）**（`...`）菜单下，而不是主工具栏中。从 4.1 升级而来的旧站点仍保留 Atto，除非管理员更改了默认设置。