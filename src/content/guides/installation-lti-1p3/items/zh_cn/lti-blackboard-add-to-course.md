管理员将 FastComments 注册为 LTI 1.3 Advantage 工具并批准机构策略后，教师即可通过标准的 Blackboard 放置点将其添加到课程中。Ultra 课程视图和原始课程视图的具体步骤有所不同，因此下面将对两者分别说明。

#### Ultra 课程视图

自 2026 年起，Ultra 课程视图是 Blackboard Learn SaaS 的默认视图。

1. 打开课程并进入 **Course Content** 页面。
2. 将鼠标悬停或点击您希望评论线程在大纲中出现的位置，然后点击紫色的 **+**（添加内容）按钮。
3. 选择 **Content Market**。Content Market 面板列出了您机构已批准的所有 LTI 工具和 Building Block 放置点。
4. 找到 **FastComments** 磁贴并点击它。Blackboard 会在您打开 **+** 菜单的位置创建一个内容项。
5. 对于将 **Hide from students** 关闭作为个人默认设置的教师，该项目默认以“对学生可见”的条目形式出现在大纲中。如果您的默认设置是 **Hidden**，则该项目创建时为隐藏状态，您可以在准备好后在该项目行上切换可见性选择器。
6. 要重命名该项目，请点击大纲中的标题并输入新标签。学生在大纲中看到的标题与 FastComments 线程标识符相互独立，因此随时重命名都是安全的。

如果您没有看到 **Content Market** 选项，说明您的机构隐藏了该放置点。您也可以通过同一 **+** 菜单中 **LTI Tools** 组下的 **More tools** 访问相同的选择器。

#### 原始课程视图

原始课程视图在 Learn SaaS 中仍然受支持，并且仍是 2024 年第四季度 CU 版本线上自托管 Learn 9.1 站点的主要体验。

1. 打开课程并进入某个 **Content Area**（例如课程菜单中默认的 **Information** 或 **Content** 区域）。
2. 使用页面右上角的开关打开 **Edit Mode**。
3. 在操作栏中点击 **Build Content**。
4. 在 **Learning Tools** 子菜单下，点击 **FastComments**。Learning Tools 子菜单是在管理员注册工具后由 LTI 1.3 工具放置点填充的。如果您没有看到它，请参阅下方的注意事项部分。
5. 在 **Create FastComments** 表单中，设置：
   - **Name**：学生在内容区域中看到的标签。
   - **Description**：可选文本，显示在嵌入线程上方。
   - **Permit Users to View this Content**：是/否可用性开关。
   - **Track Number of Views**：如果您需要 Blackboard 的单项查看统计，请启用此选项。FastComments 独立运行自己的分析功能。
   - **Date and Time Restrictions**：可选的 **Display After** / **Display Until** 时间窗口。
6. 提交。该工具将作为可点击的项目出现在内容区域中。

#### 在项目或文档中嵌入

在两种课程视图中，教师都可以通过内容编辑器的 LTI Advantage 按钮将 FastComments 内联嵌入到 Item、Document 或任何富文本字段的正文中。

Ultra 课程视图：

1. 创建或编辑一个 **Document**。
2. 在文档正文中您希望线程出现的位置点击 **Add content**。
3. 在编辑器工具栏中，打开 **Insert content** 菜单并点击 **Content Market**（LTI Advantage / Deep Linking 入口）。
4. 选择 **FastComments**。FastComments 会询问评论样式：保留 **Comments**，或选择 **Collab Chat**（或 **Collab Chat + Comments**）并粘贴一段阅读材料。点击 **Add**，Blackboard 会在光标位置向文档正文插入一个嵌入块。参见 [评论样式](#lti-commenting-styles)。
5. 保存文档。学生滚动经过时会看到线程内联呈现。

原始课程视图：

1. 编辑任何带有富文本正文的项目。
2. 在内容编辑器工具栏中，点击 **Add Content** 加号图标并选择 **Content Market**（在较旧的 2024 年第四季度 CU 中标记为 **Add Content from External Tool**）。
3. 选择 **FastComments**，选择一种评论样式，然后点击 **Add**。编辑器会插入一个引用深度链接资源的占位块。
4. 提交该项目。

每个深度链接嵌入都会产生自己的 FastComments 线程，因此包含两个嵌入 FastComments 块的 Item 会有两个独立的评论流。

#### 可见性、发布条件和分组限制

对于叠加在其上的访问控制规则，FastComments 内容项的行为与任何其他 Blackboard 内容项相同。

- Ultra：点击行上的可见性选择器（**Visible to students**、**Hidden from students**、**Conditional availability**）。条件可用性支持日期/时间窗口、针对成绩册项目的表现规则，以及针对课程分组的成员规则。
- 原始视图：打开项目的上下文菜单并选择 **Adaptive Release** 或 **Adaptive Release: Advanced**，以按日期、成员资格、成绩或审阅状态对工具进行限制。使用项目上的 **Set Group Availability** 可限制为特定课程分组。

FastComments 遵循 Blackboard 限制机制做出的任何决定。如果 Blackboard 对某个学生隐藏了该项目，则该学生的 LTI 启动永远不会发生，他们也不会出现在审核视图中。

#### 成绩册行为

FastComments 不会通过 LTI Advantage Assignment and Grade Services 回报成绩。不会为 FastComments 内容项自动创建成绩列。

如果您的 Blackboard 租户被配置为无论评分元数据如何，都为每个新内容项自动创建成绩册列，那么无论如何都会出现一个空列。要隐藏它：

- Ultra：打开 **Gradebook**，点击列标题，选择 **Edit**，然后关闭 **Show to students** 和 **Include in calculations**。或者，如果您的机构允许对未评分项目删除列，也可以使用 **Delete**。
- 原始视图：打开 **Grade Center**，点击列的箭头，选择 **Hide from Users (on/off)**，并可选择在 **Column Organization** 下选择 **Hide from Instructor View**。

#### 学生看到的内容

当学生打开 FastComments 项目或滚动到嵌入块时：

1. Blackboard 向 FastComments 发起 LTI 1.3 消息。学生通过 SSO 使用其 Blackboard 身份（姓名、电子邮件、头像、角色）登录，无需看到登录表单。
2. 评论线程在 iframe 中呈现。根据在 FastComments 中配置的评论组件设置，线程、回复、提及和表情反应均可用。
3. 他们的评论归属于其 Blackboard 账户。如果学生稍后在 Blackboard 中编辑其姓名或照片，下次启动时会更新 FastComments 个人资料。

从 Blackboard 到 FastComments 的角色映射：

- **System Administrator** 和 **Course Builder** 映射到 FastComments **admin**。
- **Instructor** 和 **Teaching Assistant** 映射到 FastComments **moderator**。
- **Student**、**Guest** 和 **Observer** 映射到 FastComments **commenter**。

审核员在线程中的每条评论上都能看到内联的审核控件（置顶、隐藏、封禁、删除）。

#### 锁定公共访问（推荐）

默认情况下，FastComments 评论数据是公开可读的。任何能够猜到线程 URL 或 API 端点的人都可以查看其评论，即使在 Blackboard 之外也是如此。对于课程讨论，您几乎肯定希望将查看权限限制为仅限已选课的学生。

打开您的 <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">组件自定义页面</a> 并创建一条启用 **Require SSO To View Comments** 的规则，然后将安全级别设置为 **Secure SSO**，这样线程只能通过签名的 LTI 启动加载。

完整操作步骤请参见 [使用单点登录保护评论线程](/guide-customizations-and-configuration.html#sso-require-to-view-comments)，包括如何将规则范围限定为单个域或页面。

#### 线程作用域

FastComments 按 **(Blackboard 主机、课程 ID、资源链接 ID)** 对每个线程进行作用域限定。同一课程中的两个 FastComments 项目会产生两个线程。同一项目被复制到两个课程外壳中（例如通过课程复制）会产生两个线程，因为 Blackboard 在复制过程中会颁发新的资源链接 ID。要在课程复制之间保持共享线程，请在启动复制之前使用 Deep Linking 并在 FastComments 中配置显式的线程 URN。

#### Blackboard 特有的注意事项

**FastComments 磁贴在 Build Content 菜单（原始视图）或 Content Market（Ultra 视图）中缺失。** 管理员已批准该工具，但机构策略阻止了相关放置点。前往 **Administrator Panel** > **Integrations** > **LTI Tool Providers**，编辑 FastComments 条目，并确认 **Course Content Tool**（原始视图）和 **Course Content Tool - allow students** / **Deep Linking content tool**（Ultra 视图）放置点均已启用。保存并刷新课程页面。

**启动时出现 "Tool not configured for this context" 或 "Tool is not deployed" 错误。** 动态注册期间注册的部署范围与课程所属的机构上下文不匹配。在 Blackboard 的工具提供程序条目中，验证 **Deployment ID** 是否与 FastComments 在其 LTI 1.3 Configuration 页面上针对此租户显示的内容一致。如果不一致，请删除该放置点，并从新的注册 URL 重新运行动态注册（<a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">在此获取</a>）。

**iframe 高度看起来固定或内容被截断。** 某些 Blackboard 租户带有严格的内容安全策略（CSP），会阻止默认的 LTI iframe 调整大小 postMessage。FastComments 同时发出 Canvas 风格的 `lti.frameResize` 消息和 IMS 规范格式的 `org.imsglobal.lti.frameResize` 消息以最大化兼容性，但租户级别的 CSP 覆盖会阻止父级监听器。请您的管理员确认 `*.fastcomments.com` 在 LTI 工具允许列表中，并且没有自定义 CSP 头剥离 postMessage 事件。此后无需进一步配置即可正常调整大小。

**课程复制会复制线程。** Blackboard 课程复制会为 LTI 放置点颁发新的资源链接 ID，因此复制的课程以空线程开始。这是预期行为。如果您需要复制的课程继承原始线程，请在复制之前设置带有显式线程 URN 的 Deep Linking，或联系 FastComments 支持以批量重新映射线程 ID。

**学生启动时看到通用的 Blackboard 错误。** 原因是缺少或过期的 `email` 声明。确认 FastComments 的机构策略在 **User Fields to Send** 下已启用 **Role**、**Name** 和 **Email Address**。保存，然后在新的浏览器会话中再次启动。