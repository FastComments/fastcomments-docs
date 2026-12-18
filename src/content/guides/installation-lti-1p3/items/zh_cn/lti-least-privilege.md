FastComments 的 LTI 1.3 集成遵循最小权限原则：仅使用识别用户、将评论关联到正确课程和资源以及应用基于角色的权限所需的启动声明。

本页的其余部分列出了该集成使用的每一项声明、未请求的每一项 LTI Advantage 服务，以及未收集的每一类数据。安全与采购审查人员可以直接从下表中提取答案。

## 从 LMS 接收的数据元素

每次 LTI 1.3 启动都携带来自 LMS 的签名 JWT。FastComments 从该 JWT 中提取以下声明，不使用其他任何内容：

| 字段 | LTI 声明 | 用途 | 是否必需 | 是否存储 |
|-------|-----------|---------|----------|--------|
| 用户标识符 | `sub` | 在多次启动中一致地标识用户，使同一人解析为同一个 FastComments SSO 用户 | 是 | 是，作为稳定内部 SSO ID 的一部分 |
| 显示名称 | `name` | 显示在用户评论旁边的署名 | 是（如果缺失则回退为 "LMS User"） | 是 |
| 电子邮件 | `email` | 账户匹配、通知、审核、支持通信 | 可选（没有它集成也能工作） | 提供时存储 |
| 头像 URL | `picture` | 显示在用户的评论上 | 可选 | 仅存储 URL；FastComments 不会下载或重新托管该图片 |
| 角色 | `https://purl.imsglobal.org/spec/lti/claim/roles` | 确定用户是管理员、教师（版主）还是学习者 | 是 | 在 SSO 会话上派生出 `isAdmin` / `isModerator` 标志 |
| 课程上下文 | `https://purl.imsglobal.org/spec/lti/claim/context`（`id`、`title`） | 将评论线程与正确的 LMS 课程关联 | 是 | 是，作为解析后的页面标识符的一部分 |
| 资源链接 | `https://purl.imsglobal.org/spec/lti/claim/resource_link`（`id`） | 将评论与课程内正确的活动或工具放置位置关联 | 存在时必需 | 是，作为解析后的页面标识符的一部分 |
| 部署 ID | `https://purl.imsglobal.org/spec/lti/claim/deployment_id` | 将启动路由到正确的 FastComments 租户配置 | 是 | 是，存储在 FastComments LTI 配置记录上 |

## 注册时声明的声明与作用域

在 LTI 1.3 动态注册期间，FastComments 以 `scope: ""`（无额外 OAuth 作用域）注册自身，并仅声明以下 OpenID Connect 声明：

`iss`、`sub`、`name`、`email`、`picture`

它注册了两种消息类型：

- `LtiResourceLinkRequest` - 进入 FastComments 的标准课程启动。
- `LtiDeepLinkingRequest` - 允许教师将 FastComments 工具放置到课程内。

不会从 LMS 请求任何额外的访问令牌。

## 未请求的 LTI Advantage 服务

| 服务 / 作用域 | 是否请求？ | 原因 |
|------------------|------------|--------|
| 姓名与角色提供服务（NRPS） | 否 | 集成不需要课程名册；用户身份随每次启动提供 |
| 作业与成绩服务（AGS）- lineitem、score、result 作用域 | 否 | 集成不感知成绩册 |
| 超出标准放置返回的深度链接 | 无额外数据 | 深度链接仅用于教师放置工具；不会枚举任何课程内容。对于 Collab Chat 样式，FastComments 存储的是教师粘贴到其自身选择器中的标题和文本，而不是从 LMS 读取的任何内容 |

## 未收集的数据

除 LTI 本身之外，FastComments 不会从 LMS 或用户处请求或接收以下内容：

| 类别 | 是否收集？ |
|----------|------------|
| 学生成绩 | 否 |
| 作业提交 | 否 |
| 考勤记录 | 否 |
| 完整课程名册 | 否 |
| 政府标识符 | 否 |
| 出生日期 | 否 |
| 邮寄地址或电话号码 | 否 |
| 财务信息 | 否 |
| LMS 管理员凭据 | 否 |

## 访问边界

- FastComments 仅接收由 LMS 注册密钥签名的已授权 LTI 1.3 启动内的数据。该集成不会回调 LMS 获取额外信息。
- 启动令牌为一次性使用且有效期短。重放或过期的令牌将被拒绝。
- LMS 管理员控制工具在其平台内的部署位置。例如，D2L Brightspace 支持按部署的组织单元范围限制和按部署的安全设置，使管理员能够将工具限制在特定课程或组织单元，而不是全局可用。Moodle、Blackboard、Sakai 和 Schoology 在其 LTI 1.3 实现中提供等效的按部署控制。

## 存储与保留

FastComments 在活跃评论服务期间内并根据客户配置的保留设置保留 LTI 派生数据。评论数据存储在静态加密的生产存储中。在账户终止或书面删除请求时，FastComments 会根据适用协议删除或匿名化客户数据。

有关完整的存储和数据处理细节，请参阅 <a href="https://fastcomments.com/privacy-policy" target="_blank">FastComments 隐私政策</a>。

## 审查节奏

任何需要额外声明、作用域或 LTI Advantage 服务的新 LTI 功能，在发布前都会经过审查，以确认所请求的访问对于所交付的功能是必要且适度的。

## 用于安全问卷的简短声明

> FastComments 在其 LTI 1.3 集成中应用最小权限和数据最小化原则。该集成仅使用验证用户身份（`sub`、`name`、`email`、`picture`）、确定其角色以及识别评论所属课程和资源所需的 LTI 启动声明。FastComments 不请求姓名与角色提供服务、作业与成绩服务、成绩册数据、考勤、完整名册或 LMS 管理访问权限。LMS 管理员保留对该工具在哪些组织单元、课程和部署中可用的控制权。