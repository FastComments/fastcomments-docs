FastComments 在平台注册完成后，教师即可使用平台标准的外部工具流程将其添加到课程内容中。本页涵盖 Sakai 23.x 和 Schoology Enterprise。

#### 锁定公开访问（推荐）

默认情况下，FastComments 的评论数据在两个平台上都是公开可读的。任何能猜到线程 URL 或 API 端点的人都可以查看其评论，即使不在 Sakai 或 Schoology 之内。对于课程讨论，您几乎肯定希望将查看权限限制为仅限已注册的学生。

打开您的 <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">widget customization page</a>，创建一条启用 **Require SSO To View Comments** 的规则，然后将安全级别设置为 **Secure SSO**，这样线程只能通过签名的 LTI 启动加载。

完整操作步骤请参阅 [Protecting Comment Threads With Single-Sign-On](/guide-customizations-and-configuration.html#sso-require-to-view-comments)，包括如何将规则限定到单个域名或页面。

#### Sakai

**1. 将 FastComments 添加到站点**

站点维护者按站点启用该工具：

1. 打开站点，在左侧导航中点击 **Site Info**。
2. 点击 **Manage Tools**。
3. 滚动到 **External Tools** 列表，将 **FastComments** 切换为开启。
4. 点击 **Continue**，检查工具列表，然后点击 **Finish**。

FastComments 现在会作为左侧导航项出现在站点中。

**2. 调整左侧导航项的顺序**

前往 **Site Info** > **Tool Order**。将 **FastComments** 拖动到所需位置并点击 **Save**。您还可以在此屏幕上重命名导航标签，并对其对学生隐藏。

**3. 在 Lessons 页面中内嵌**

要将 FastComments 直接放置在 Lessons 页面内，而不是作为独立的左侧导航工具：

1. 打开站点中的 **Lessons** 工具。
2. 点击 **Add Content** > **Add External Tool**。
3. 从列表中选择 **FastComments**。
4. 如果 FastComments 在注册时声明了 Deep Linking，Sakai 会打开 FastComments 评论样式选择器：保留 **Comments**，或选择 **Collab Chat**（或 **Collab Chat + Comments**）并粘贴一段阅读材料，然后点击 **Add**。如果未声明 Deep Linking，Sakai 会插入一个默认的带评论的启动链接。
5. 保存 Lessons 项目。

每个嵌入实例都有自己的线程，范围限定于该资源链接。

**4. 针对学生访问的权限调整**

Sakai 通过 Realms 控制外部工具的启动。要确认学生可以启动 FastComments：

1. 以 Sakai 管理员身份登录，打开 **Administration Workspace** > **Realms**。
2. 打开相关的 realm（例如 `!site.template.course` 或特定站点的 realm）。
3. 确认 `access` 角色已启用 `lti.launch`，并且 **external.tools** 组中的角色权限已授予。
4. 保存 realm。

对于站点级别的覆盖，维护者可以在 **Site Info** > **Tool Order** 中按角色调整工具可见性，对每个角色隐藏或显示 FastComments。

**5. 学生看到的内容**

学生点击 FastComments 左侧导航项（或滚动到嵌入的 Lessons 区块），直接进入线程化评论视图。SSO 是自动的：Sakai 在 LTI 启动中发送用户身份，FastComments 使用其 Sakai 账户为其登录。

角色映射：

- Sakai `Instructor` -> FastComments 版主
- Sakai `Admin`（Administration Workspace 中的管理员）-> FastComments 管理员
- Sakai `Student` / `access` -> FastComments 评论者

**6. Sakai 注意事项**

- **Manage Tools 中看不到工具。** 如果 FastComments 未出现在 External Tools 列表中，Sakai 管理员需要打开工具注册表（**Administration Workspace** > **External Tools** > **FastComments**）并将 **Stealthed** 设置为 `false`。Stealthed 工具会从按站点的 Manage Tools 选择器中隐藏。
- **在共享会话的浏览器中启动失败。** Sakai 的门户 CSRF 令牌绑定到浏览器会话。如果学生在不同标签页中登录了两个 Sakai 站点，或会话已过期，启动会返回 403。解决方法：关闭其他 Sakai 标签页，退出登录，重新登录，然后重新启动。如果这种情况在整个集群中发生，管理员还可以调高 `sakai.csrf.token.cache.ttl`。
- **框架嵌入。** 确认 `sakai.properties` 中的 `lti.frameheight` 足够大（600 或更高），以免评论线程在 Lessons 页面内被裁剪。

#### Schoology

Schoology Enterprise 有两种安装场景。在将工具添加到课程之前，请先确认适用哪一种。

**1. 两种安装场景**

- **(a) 企业级安装。** Schoology 系统管理员已在组织级别安装了 FastComments，并将其分配给所有课程或特定课程模板。教师无需安装，直接进行"Add Materials"。
- **(b) 教师自行安装。** 教师从 **Course Options** > **External Tools** > **Install LTI Apps** 将工具安装到单个课程中。自行安装要求系统管理员先在组织级别批准 FastComments 应用。

**2. 将 FastComments 添加为课程材料**

在课程内：

1. 打开课程并前往 **Materials**。
2. 点击 **Add Materials** > **Add File/Link/External Tool**。
3. 选择 **External Tool**。
4. 从已注册工具列表中选择 **FastComments**。
5. 设置 **Name**（这是学生在材料列表中看到的名称）和可选的 **Description**。
6. 将 **Enable Grading**（成绩回传）保持为 **OFF**。FastComments 不会向 Schoology 回报成绩，因此启用成绩回传会创建一个空的成绩册列。
7. 点击 **Submit**。

该材料现在会出现在课程材料列表中，点击时会打开 FastComments 线程。

**3. 通过富文本编辑器内嵌**

如果系统管理员在注册时为 FastComments 启用了 Deep Linking 放置，教师可以将评论线程嵌入到任何富文本字段中（作业说明、页面正文、讨论提示）：

1. 在目标页面上打开富文本编辑器。
2. 点击工具栏中的 **External Tool**（拼图块）图标。
3. 选择 **FastComments**。
4. 在 FastComments 评论样式选择器中，保留 **Comments** 或选择一种 Collab Chat 样式并粘贴一段阅读材料，然后点击 **Add**。请参阅 [Commenting Styles](#lti-commenting-styles)。
5. 保存页面。

如果富文本编辑器中未出现 External Tool 按钮，则说明此租户上该工具的 Deep Linking 已被禁用。请参阅下方的注意事项。

**4. 可见性与分班分配**

Schoology 通过 Course Options 按分班控制工具的可用性：

1. 在课程中，点击 **Course Options** > **External Tools**。
2. 对于每个已安装的 LTI 应用，您可以控制它是可用于课程中的所有分班还是特定分班。
3. 要将 FastComments 限制到某些分班，请取消勾选不应看到该工具的分班。
4. 分班级别的访问也会限制哪些分班能看到 **Add Materials** > **External Tool** 中的 FastComments 条目。

**5. 学生看到的内容**

学生点击 FastComments 材料（或滚动到内嵌内容），进入线程化讨论。SSO 通过 Schoology LTI 启动在其 Schoology 账户下自动完成。

角色映射：

- Schoology `Administrator` -> FastComments 管理员
- Schoology `Instructor` -> FastComments 版主
- Schoology `Student` -> FastComments 评论者

**6. Schoology 注意事项**

- **仅限 Enterprise。** 个人和免费 Schoology 账户无法安装 LTI 1.3 工具。如果您的租户使用免费版，Course Options 中将没有 **External Tools** 选项。请升级到 Schoology Enterprise 以使用 FastComments。
- **租户默认禁用 Deep Linking。** 一些 Schoology 租户在组织级别限制 Deep Linking 放置。在这种情况下，教师只能看到 **Add Materials** > **External Tool** 流程，而看不到富文本编辑器中的 External Tool 按钮。要启用内嵌，系统管理员需前往 **System Settings** > **Integration** > **LTI 1.3** > **FastComments** 并启用 **Content Item / Deep Linking** 放置，然后保存。
- **按分班分配覆盖。** 如果 FastComments 在企业级别分配，但教师在 **Add Materials** 中看不到它，则该课程的分班被排除在组织级分配之外。请让系统管理员将该分班添加到 FastComments 应用分配中。
- **材料名称与线程标识。** 在 Schoology 中重命名材料不会移动评论线程。线程以 LTI 资源链接 ID 为键，因此重命名会保留同一线程；删除并重新创建材料会创建一个新的空线程。