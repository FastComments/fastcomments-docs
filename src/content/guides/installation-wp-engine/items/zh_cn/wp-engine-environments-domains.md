FastComments 组件仅加载在您账户的[域名配置页面](https://fastcomments.com/auth/my-account/configure-domains)中列出的域名上。请添加网站打开时使用的每个域名。

#### 环境域名

WP Engine 网站可以拥有生产（Production）、预发布（Staging）和开发（Development）环境。每个环境都有一个格式为 `environmentname.wpenginepowered.com` 的默认域名（[管理站点和环境](https://wpengine.com/support/environments/)）。请在域名配置页面添加以下内容：

- 生产环境的自定义域名，例如 `example.com` 和 `www.example.com`。
- 插件处于激活状态的每个预发布或开发环境的 `environmentname.wpenginepowered.com` 域名。
- 生产环境的 `environmentname.wpenginepowered.com` 域名（如果在自定义域名指向该网站之前，网站是通过该域名打开的）。

#### 复制环境

在用户门户中使用 `Push to` 或 `Pull from` 创建的副本，当您选择 `Full`，或选择 `Custom` 并勾选数据库表时，会包含数据库（[复制环境](https://wpengine.com/support/copy-site/)）。数据库中包含 FastComments 插件的设置，因此从生产环境复制而来的预发布环境会使用相同的 FastComments 账户，并加载与生产环境相同的评论线程，因为插件是通过 WordPress 文章 ID 来标识每个线程的。在预发布环境发布的评论会出现在生产网站上。测试完成后，请从 FastComments 审核页面删除测试评论。

复制的数据库中还包含将插件连接到 FastComments 的令牌（token），因此副本会使用同一账户运行自己的评论同步。当预发布和开发环境不在测试状态时，请停用插件。停用插件会从该环境的数据库中移除令牌，并停止该环境中的同步。这不会影响生产网站。

诸如缓存排除之类的 WP Engine 配置不会在环境之间复制。请分别检查每个环境上的 `Alternate cron` 开关。