FastComments 组件仅在您账户的[域名配置页面](https://fastcomments.com/auth/my-account/configure-domains)中列出的域名上加载。请添加网站打开时使用的每个域名，包括生产环境、预发布环境和预览主机名。

#### 预览 URL

没有主域名的应用在预览模式下通过 `*.pressdns.com` 子域名提供服务，并且所有缓存都在预览 URL 上被禁用（[了解预览模式](https://support.pagely.com/hc/en-us/articles/360034968292-Understanding-Preview-Mode)）。要在预览 URL 上测试 FastComments，请将该主机名添加到域名配置页面。

#### 预发布站点

Pagely 预发布站点是一个独立的应用，拥有自己的主域名，通常是诸如 `staging.example.com` 的子域名（[创建预发布环境](https://support.pagely.com/hc/en-us/articles/115001622571-Creating-a-Staging-Environment)）。请在域名配置页面上添加预发布域名。

[Pagely Sync](https://support.pagely.com/hc/en-us/articles/203115924-Cloning-WordPress-Sites-with-Pagely-Sync) 会同时复制文件和数据库，因此从生产环境克隆的预发布站点会保留 FastComments 插件设置以及将插件连接到您 FastComments 账户的令牌。预发布站点会加载与生产环境相同的评论线程，因为插件通过 WordPress 文章 ID 标识每个线程。

自 3.20.0 版本起，插件会检测到站点运行在与最初连接时不同的地址上。它会停止在该站点上同步评论和用户，并在 WordPress 管理后台显示一条通知，提供三个选项：

- `This is a copy`：同步保持关闭，该站点上的评论为只读。预发布站点请使用此选项。
- `The site moved`：连接迁移到此地址，同步在此恢复。旧地址上的站点将停止同步。
- `This is a new site`：站点与 FastComments 断开连接，设置重新开始。WordPress 中的评论会被保留。

在管理员做出选择之前，预发布站点的访问者仍然可以发表评论，并且这些评论会出现在生产站点上。例外情况是 WordPress 报告的环境类型不是 `production` 的站点。在做出选择之前，这些站点上的评论为只读。每次克隆到新的预发布地址后，请选择 `This is a copy`。

无论站点地址如何，若要保持站点处于暂停状态，请在其 `wp-config.php` 中添加 `define('FASTCOMMENTS_SAFE_MODE', true);`。在该行被移除之前，同步保持关闭，评论为只读。

#### 域名别名

如果站点在 Atomic 中应用的 `Domains` 标签页下添加的其他域名上响应（[在 Atomic 中添加域名别名](https://support.pagely.com/hc/en-us/articles/200237610-Adding-Domain-Aliases-in-Atomic)），例如 `www.example.com`，也请在域名配置页面上添加每个别名。