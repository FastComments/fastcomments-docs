通过 SSO（单点登录），已登录您 Joomla 网站的用户将使用其 Joomla 账户发表评论。无需创建单独的账户，也无需运行用户同步。相关设置位于插件的 **Single Sign-On**（单点登录）选项卡中。

<div class="screenshot white-bg">
    <div class="title">单点登录设置</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-sso-settings.webp" alt="单点登录设置" />
</div>

## SSO 模式

### None（无）

默认模式。访客以游客身份或使用 FastComments 账户发表评论。

### Secure（安全）

使用您的 API Secret 通过 [HMAC-SHA256](https://en.wikipedia.org/wiki/HMAC) 对每个用户的身份进行签名，以便 FastComments 进行验证。这是唯一能防止访客冒充其他用户发帖的模式，也是在设置 API Secret 后推荐使用的模式。在输入 API Secret 之前，Secure 模式的行为与 None 模式相同，因此评论组件不会要求已登录的用户再次登录。

### Simple（简单）

将用户的姓名、电子邮件和头像传递给 FastComments，但不进行签名。无需 API Secret。

## 其他设置

| 设置 | 说明 |
|---|---|
| **Commenter Name**（评论者姓名） | 在评论中显示 Joomla 的 **Name**（姓名）或 **Username**（用户名）。 |
| **Gravatar Avatars**（Gravatar 头像） | 使用每个用户的 Gravatar 作为其头像。Gravatar URL 包含用户电子邮件地址的哈希值。 |

Joomla 超级用户会以管理员身份传递给 FastComments，因此他们可以通过评论组件进行审核。组件的登录和登出链接指向 Joomla 的登录页面和登出任务，并将用户返回到文章页面。

<sup>（可选）</sup>将您的管理员添加到 [Users & Administrators](https://fastcomments.com/auth/my-account/users)，将审核员添加到 [Comment Moderators](https://fastcomments.com/auth/my-account/moderate-comments/moderators)，以便为他们启用统计跟踪。

## 更改用户数据

在对用户数据进行签名之前，插件会触发 `onFastCommentsUserData` 事件。插件可以修改这些数据，例如添加 `displayLabel` 或为某个用户组设置 `isModerator`。该事件的参数包括 `subject`（Joomla 用户）、`userData` 和 `mode`（`secure` 或 `simple`）。[README](https://github.com/FastComments/fastcomments-joomla#changing-the-sso-user-data) 中有一个示例插件。

有关 SSO 的一般工作原理，请参阅自定义文档中的 [SSO 部分](/guide-customizations-and-configuration.html#sso)。