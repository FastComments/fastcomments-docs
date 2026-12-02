#### 平台域名

每个 Pantheon 环境都通过一个平台域名提供服务：

- Dev：`dev-<site>.pantheonsite.io`
- Test：`test-<site>.pantheonsite.io`
- Live：`live-<site>.pantheonsite.io`
- Multidev：`<env>-<site>.pantheonsite.io`

FastComments 只会在您账户的[域名配置页面](https://fastcomments.com/auth/my-account/configure-domains)中列出的域名上加载。请添加 Live 站点的自定义域名，以及您启用 FastComments 查看站点的每个平台域名。

#### 环境之间的代码与内容

代码通过部署从 Dev 迁移到 Test 再到 Live。内容则向下流动：每个环境都有自己的数据库和文件，Test 和 Dev 可以用 Live 数据库的副本进行刷新。因此，FastComments 插件或模块必须在每个环境中单独激活或启用，其设置也是按环境存储的。

当 Test 或 Dev 获得 Live 数据库的副本时，该副本包含保存在 Live 上的 FastComments 设置。

#### Dev 和 Test 上的评论线程

页面的评论线程由内容 ID 标识，而不是由域名标识。WordPress 插件使用文章 ID，Drupal 模块使用 `drupal-<entity type>-<entity ID>`，除非字段设置了自定义标识符。当 Dev 或 Test 拥有 Live 数据库的副本并使用相同的 FastComments 账户时，Dev 或 Test 上的文章会显示与 Live 上相同的评论线程，并且在那里发布的评论也会出现在 Live 上。请在 FastComments 审核仪表板中删除测试评论。

在 WordPress 上，复制的数据库还包含将插件连接到 FastComments 的令牌，因此 Dev 或 Test 站点会使用同一账户运行自己的评论同步。当不进行测试时，请在 Dev 和 Test 上停用该插件。停用插件会从该环境的数据库中移除令牌并停止那里的同步。这不会影响 Live。

#### 休眠的环境

Pantheon Cron 不会在处于空闲状态并已休眠的环境中运行。在 WordPress 上，当环境处于休眠状态时，插件的同步不会运行。该小部件不依赖于 cron。