FastComments 小部件仅在您账户的[域名配置页面](https://fastcomments.com/auth/my-account/configure-domains)中列出的域名上加载。请添加网站打开时使用的每个域名，包括生产环境、暂存环境和预览主机名。

#### 预览 URL

没有主域名的应用在预览模式下通过 `*.pressdns.com` 子域名提供服务，并且所有缓存都在预览 URL 上被禁用（[了解预览模式](https://support.pagely.com/hc/en-us/articles/360034968292-Understanding-Preview-Mode)）。要在预览 URL 上测试 FastComments，请将该主机名添加到域名配置页面。

#### 暂存站点

Pagely 暂存站点是一个具有自己主域名的独立应用，通常是诸如 `staging.example.com` 之类的子域名（[创建暂存环境](https://support.pagely.com/hc/en-us/articles/115001622571-Creating-a-Staging-Environment)）。请在域名配置页面上添加暂存域名。

[Pagely Sync](https://support.pagely.com/hc/en-us/articles/203115924-Cloning-WordPress-Sites-with-Pagely-Sync) 会同时复制文件和数据库，因此从生产环境克隆的暂存站点会保留 FastComments 插件设置。暂存站点随后会使用相同的 FastComments 账户，并加载与生产环境相同的评论线程，因为插件通过 WordPress 文章 ID 标识每个线程。在暂存站点上发布的评论会出现在生产站点上。测试完成后，请从 FastComments 审核页面删除测试评论。

复制的数据库还包含将插件连接到 FastComments 的令牌，因此暂存站点会使用同一账户运行自己的评论同步。在不进行测试时，请在暂存站点上停用该插件。停用插件会从暂存数据库中删除该令牌并停止那里的同步。它不会影响生产站点。

#### 域名别名

如果网站在 Atomic 中应用的 `Domains` 选项卡下添加的其他域名上响应（[在 Atomic 中添加域名别名](https://support.pagely.com/hc/en-us/articles/200237610-Adding-Domain-Aliases-in-Atomic)），例如 `www.example.com`，也请在域名配置页面上添加每个别名。