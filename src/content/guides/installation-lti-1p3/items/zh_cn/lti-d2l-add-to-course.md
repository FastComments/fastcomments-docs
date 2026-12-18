本页面介绍在管理员注册工具并创建部署后，如何将 FastComments 添加到 Brightspace 课程中。如果工具尚未注册，请先参阅 D2L 注册指南。

<div class="screenshot white-bg">
    <div class="title">FastComments 作为单元主题嵌入 Brightspace</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-d2l-comments-in-unit.png" alt="FastComments 运行在 Brightspace 单元内，显示 threaded 评论和 @-提及选择器" />
</div>

Brightspace 提供两种内容创作体验：**Classic Content** 和 **New Content Experience**（也称为 **Lessons**）。两者都支持 FastComments，但菜单路径不同。以下各节在两者有差异之处会同时涵盖两种方式。

#### 查找 FastComments 工具

FastComments 工具出现在课程内容编辑器的两个位置：

1. 活动选择器，通过模块/单元的 **Add Existing** 按钮（在较旧版本的 Brightspace 中标记为 **Add Existing Activities**）进入。在当前的 Brightspace 版本中，FastComments 直接显示在选择器中；较旧版本将其嵌套在 **External Learning Tools** 子菜单下。无论哪种路径，都会将 FastComments 添加为独立主题。
2. HTML 编辑器中的 **Insert Stuff** 对话框，位于 **LTI Advantage** 下。这通过 LTI deep linking 流程将 FastComments 内联嵌入到 HTML 主题中。

如果 FastComments 未出现在任一选择器中，说明该部署未对课程所属的组织单元启用。请让您的 Brightspace 管理员打开 **Admin Tools** > **Manage Extensibility** > **LTI Advantage** > FastComments 工具 > **View Deployments**，打开该部署，并在 **Org Units** 下添加课程的组织单元（或其父组织单元）。

#### 将 FastComments 添加为模块主题

Classic Content：

1. 打开课程，并在导航栏中点击 **Content**。
2. 选择应承载讨论的模块（或通过 **Add a module** 创建一个）。
3. 点击 **Add Existing**（较旧版本的 Brightspace：**Add Existing Activities** > **External Learning Tools**）。
4. 在选择器中，点击 **FastComments**。Brightspace 会在模块中创建一个主题，并返回内容视图。
5. 点击新主题。使用内联标题编辑器将其重命名为具有描述性的名称，例如 `FastComments Discussion`。

New Content Experience (Lessons)：

1. 打开课程并点击 **Content**。
2. 打开应承载讨论的单元和课程。
3. 点击 **Add** > **Existing Activity** 并选择 **FastComments**（较旧版本的 Brightspace：嵌套在 **External Learning Tools** 下）。
4. 该活动会被添加到课程中。
5. 点击活动标题进行重命名。

任何用户（教师或学生）首次打开该主题时，FastComments 会为该资源链接初始化评论线程。该线程绑定到资源链接 ID，因此重命名或移动主题不会改变加载的线程。

#### 在 HTML 主题中内联嵌入 FastComments

当您希望评论出现在同一主题页面内的阅读材料、视频或其他内容下方，而不是作为单独的主题时，请使用此流程。

1. 在模块/课程中打开或创建一个 HTML 主题。
2. 点击 **Edit HTML** 打开 Brightspace HTML 编辑器。
3. 将光标放置在评论线程应出现的位置。
4. 点击 **Insert Stuff** 按钮（编辑器工具栏中的拼图图标）。
5. 在 Insert Stuff 对话框中，滚动到 **LTI Advantage** 并点击 **FastComments**。
6. FastComments 会要求选择评论样式。对于评论线程，保持 **Comments**；或选择 **Collab Chat**（或 **Collab Chat + Comments**），并粘贴一段阅读材料供学生内联高亮和讨论。点击 **Add**。参见 [评论样式](#lti-commenting-styles)。
7. Brightspace 返回 HTML 编辑器，并显示一个代表 LTI 启动的占位块。在该主题上点击 **Save and Close**。

当主题加载时，Brightspace 会将占位块替换为一个 iframe，该 iframe 通过 LTI 自动启动 FastComments。学生将看到内联的讨论线程。

单个 HTML 主题可以承载多个深度链接的 FastComments 嵌入。每个嵌入都有自己的线程，因为每个深度链接都会产生一个不同的资源链接 ID。

#### 模块主题 vs 内联快速链接

在以下情况下选择 **模块主题** 方式：

- 讨论是该模块中该步骤的主要活动。
- 您希望该主题出现在 Brightspace 的目录、完成度跟踪和 Class Progress 中。

在以下情况下选择 **内联嵌入** 方式：

- 评论应位于同一页面上其他内容的下方。
- 您不希望在目录中出现一个单独的可跟踪完成项。

#### 可见性、草稿和发布条件

新建的 FastComments 主题默认对学生可见。要在您进行设置时将其隐藏：

1. 在内容编辑器中，点击主题标题（Classic）或活动上的三点菜单（New Content Experience）。
2. 将状态设置为 **Draft**（Classic）或关闭 **Visibility** 开关（New Content Experience）。

草稿主题对学生不可见。教师和助教仍可以看到它们，并带有"Draft"徽章。

要将主题限制为特定小组或班级分区：

1. 打开该主题。
2. 点击主题标题菜单 > **Edit Properties In-place**（Classic）或 **Edit** > **Restrictions**（New Content Experience）。
3. 在 **Release Conditions** 下，点击 **Create**。
4. 选择 **Group enrollment** 或 **Section enrollment**，选择相应的小组/分区，然后保存。

发布条件与 FastComments 自身的角色映射叠加。无法看到该主题的学生不会进行 LTI 启动。

#### 学生首次启动时看到的内容

当学生点击该主题（或加载带有嵌入的 HTML 主题）时：

1. Brightspace 在后台执行 LTI 1.3 启动。
2. FastComments 接收学生的姓名、电子邮件、头像 URL 和 LMS 角色，并自动为其登录。不会出现 FastComments 登录提示。
3. 该资源链接的评论线程在 Brightspace iframe 内渲染。

启动时的角色映射：

- Brightspace `Administrator` 成为该线程的 FastComments **admin**（拥有完整的审核、删除、封禁和配置权限）。
- Brightspace `Instructor` 成为 FastComments **moderator**（置顶、隐藏、删除、封禁）。
- 所有其他角色（`Learner`、`TeachingAssistant` 等）成为标准评论者。

评论归属于学生的 Brightspace 账户。如果学生在 Brightspace 中修改了姓名或头像，下次 LTI 启动时会同步该更改。

#### 锁定公开访问（推荐）

默认情况下，FastComments 评论数据是公开可读的。任何能够猜到线程 URL 或 API 端点的人都可以查看其评论，即使在 Brightspace 之外也是如此。对于课程讨论，您几乎肯定希望将查看权限限制为仅限已注册的学习者。

打开您的 <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">widget customization page</a> 并创建一条启用 **Require SSO To View Comments** 的规则，然后将安全级别设置为 **Secure SSO**，这样线程只能通过签名的 LTI 启动加载。

完整操作步骤请参阅 [使用单点登录保护评论线程](/guide-customizations-and-configuration.html#sso-require-to-view-comments)，包括如何将规则限定到单个域名或页面。

#### iframe 高度与调整大小

FastComments 在每次线程渲染和内容更改（新评论、展开回复）时都会发出 `org.imsglobal.lti.frameResize` postMessage。Brightspace 监听此消息并调整 iframe 高度，以确保线程不会被裁剪，也不会显示内部滚动条。

如果 iframe 保持固定的较短高度：

- 确认课程是通过 HTTPS 加载的。Brightspace 的 postMessage 监听器会拒绝混合内容框架。
- 确认没有浏览器扩展阻止 postMessage 通道。
- 对于 HTML 主题中的内联嵌入，周围的 HTML 不得将 iframe 包裹在固定高度的容器中。请从父元素中移除任何内联的 `style="height: ..."`。

#### Brightspace 特有的注意事项

**工具未显示在 Add Existing 选择器中。** 该部署未对此课程的组织单元启用。管理员需要将该组织单元（或其父单元）添加到部署的 **Org Units** 列表中。仅注册工具是不够的；部署决定了哪些课程可以看到该工具。

**启动时 `deployment_id` 不匹配。** FastComments 会 TOFU 固定其首次为某个注册看到的 `deployment_id`。如果管理员删除了原始部署并创建了新部署，来自新部署的启动会因部署不匹配错误而被拒绝。解决方法是重新注册 FastComments（生成新的注册 URL（<a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">在此获取</a>）并再次运行 Dynamic Registration）；旧的配置记录会被替换。

**工具启动但显示"Invalid LTI launch"。** 课程所在的租户/组织结构与部署覆盖的范围不同，或者部署在注册后被禁用。请重新检查 **Admin Tools** > **Manage Extensibility** > **LTI Advantage** > FastComments > **Enabled** 开关以及部署的组织单元列表。

**FastComments 内缺少姓名和角色。** Brightspace 在 LTI 启动中包含 Names and Role Provisioning Services (NRPS) 声明。如果课程是从较旧的 LTI 1.1 链接升级而来，启动中会缺少 `name` 和 `email` 声明。请通过 **Add Existing** 重新添加 FastComments 主题（不要迁移旧链接），以便启动使用 LTI 1.3。

**嵌入显示登录页面而不是自动 SSO。** HTML 主题是以指向 FastComments 的普通 `<iframe>` 插入的，而不是通过 **Insert Stuff** > **LTI Advantage**。普通 iframe 会跳过 LTI 启动，并将用户带到面向公众的 FastComments 页面。请删除该 iframe，并通过 Insert Stuff 流程重新插入。