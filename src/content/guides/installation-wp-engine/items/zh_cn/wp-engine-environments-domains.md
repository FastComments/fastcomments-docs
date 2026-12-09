FastComments 组件仅加载到您账户的[域名配置页面](https://fastcomments.com/auth/my-account/configure-domains)中列出的域名上。请添加网站打开时使用的每个域名。

#### 环境域名

一个 WP Engine 站点可以拥有生产（Production）、预发布（Staging）和开发（Development）环境。每个环境都有一个格式为 `environmentname.wpenginepowered.com` 的默认域名（[管理站点和环境](https://wpengine.com/support/environments/)）。请在域名配置页面添加以下内容：

- 生产环境的自定义域名，例如 `example.com` 和 `www.example.com`。
- 插件处于激活状态的每个预发布或开发环境的 `environmentname.wpenginepowered.com` 域名。
- 生产环境的 `environmentname.wpenginepowered.com` 域名（如果在自定义域名指向该站点之前，站点是通过该域名打开的）。

#### 复制环境

在用户门户中使用 `Push to` 或 `Pull from` 创建的副本，当您选择 `Full`，或选择 `Custom` 并勾选数据库表时，会包含数据库（[复制环境](https://wpengine.com/support/copy-site/)）。数据库中包含 FastComments 插件设置以及将插件连接到您 FastComments 账户的令牌。从生产环境复制而来的预发布环境会加载与生产环境相同的评论线程，因为插件通过 WordPress 文章 ID 来标识每个线程。

从 3.20.0 版本开始，插件会检测到站点运行在与最初连接时不同的地址上。它会停止在该环境中同步评论和用户，并在 WordPress 管理后台显示一条包含三个选项的通知：

- `This is a copy`：在该环境中同步保持关闭，评论为只读。请对预发布和开发环境使用此选项。
- `The site moved`：连接迁移到此地址，并在此恢复同步。旧地址上的站点将停止同步。
- `This is a new site`：站点与 FastComments 断开连接，并重新开始设置。WordPress 中的评论会被保留。

在管理员做出选择之前，访问副本的访客仍然可以发表评论，并且这些评论会显示在生产站点上。例外情况是 WordPress 报告的环境类型不是 `production` 的环境。在做出选择之前，那里的评论是只读的。首次将生产环境复制到某个环境后，请选择 `This is a copy`。

在插件已连接之后，将生产环境的 WordPress 地址从其 `environmentname.wpenginepowered.com` 域名更改为自定义域名，同样属于地址变更。在此期间，生产环境上的评论仍可正常使用。请选择 `The site moved` 以恢复同步。

要让某个环境无论其地址如何都保持暂停状态，请在其 `wp-config.php` 中添加 `define('FASTCOMMENTS_SAFE_MODE', true);`。在该行被移除之前，同步保持关闭，评论为只读。

诸如缓存排除之类的 WP Engine 配置不会在环境之间复制。请分别检查每个环境上的 `Alternate cron` 开关。