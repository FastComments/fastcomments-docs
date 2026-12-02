#### Kinsta 域名

FastComments 仅在您账户的[域名配置页面](https://fastcomments.com/auth/my-account/configure-domains)中列出的域名上加载。请添加网站所服务的每个域名：

- 网站的自定义域名，例如 `example.com`。
- 临时域名 `sitename.kinsta.cloud`（如果访客或测试人员会使用它）。该域名列在 MyKinsta 中网站的 `Domains` 页面下。
- 演练环境（staging）域名（如果您在演练环境上测试 FastComments）。标准演练环境使用 `stg-sitename-environmentname.kinsta.cloud`，高级演练环境使用 `env-sitename-environmentname.kinsta.cloud`。较旧的演练环境可能使用 `staging-sitename.kinsta.cloud`。

#### 演练环境

Kinsta 演练环境是线上站点的一个副本。演练环境默认禁用 Kinsta 的全页缓存，且线上环境的服务器 cron 任务在演练环境中不会运行（[Kinsta 文档：演练环境](https://kinsta.com/docs/wordpress-hosting/staging-environment/)）。

当从已经运行 FastComments 的线上站点创建演练环境时，复制的数据库会包含插件的设置以及将其连接到您 FastComments 账户的令牌。

插件通过文章 ID（而非域名）来识别文章的评论线程。演练环境副本中的文章会显示与线上文章相同的评论线程，并且在演练环境中发布的评论也会出现在线上。请在 FastComments 审核仪表板中删除测试评论。

复制的令牌允许演练站点使用同一账户运行自己的评论同步。当不在测试时，请在演练环境中停用该插件。停用插件会从演练数据库中移除该令牌并停止那里的同步。这不会影响线上站点。

#### 将演练环境推送到线上

Kinsta 可以将文件、数据库或两者从演练环境推送到线上。推送数据库会替换线上数据库，并且自演练环境创建以来在线上站点所做的评论和其他更改将会丢失。

要将 FastComments 插件从演练环境迁移到线上，请仅推送 `Files`，然后在线上站点激活插件并运行 FastComments 设置。在线上运行设置会上传线上站点当前的评论。