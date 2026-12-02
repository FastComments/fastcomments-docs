代码在 Dev 环境中添加，然后部署到 Test 和 Live。每个环境都有自己的数据库，因此插件或模块需要在每个环境中分别激活和配置。

#### WordPress

1. 将 Dev 环境设置为 SFTP 连接模式，在 Dev 站点的 WordPress 后台通过 `Plugins > Add New` 安装 FastComments 插件，并在 Pantheon Site Dashboard 中提交更改。
2. 将代码部署到 Test 和 Live，并在 Live 上激活插件。
3. 在 Live 上运行 FastComments 设置。
4. 可选：在插件的 `Advanced Settings` 中将 `Sync Interval` 选择为 `Every hour`。Pantheon Cron 每小时运行一次 WP-Cron。

#### Drupal

1. 在站点仓库的本地克隆中，运行 `composer require drupal/fcom`，提交 `composer.json` 和 `composer.lock`，并推送到 Dev。
2. 使用 `terminus drush <site>.dev -- en fastcomments -y` 启用模块，并在 `/admin/config/content/fastcomments` 进行配置。
3. 将代码部署到 Test 和 Live，然后在每个环境中启用并配置该模块。

#### 两者通用

在[域名配置页面](https://fastcomments.com/auth/my-account/configure-domains)上添加站点的自定义域名以及您使用的 `pantheonsite.io` 域名。无需更改任何 Global CDN 设置。