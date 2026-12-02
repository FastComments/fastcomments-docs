FastComments 模块已发布在 [drupal.org/project/fcom](https://www.drupal.org/project/fcom)。它支持 Drupal 10 和 11，并要求 PHP 8.1 或更高版本。Composer 包名为 `drupal/fcom`，模块的机器名称为 `fastcomments`。它仅依赖于核心的 `user` 和 `field` 模块。

#### 使用集成 Composer 添加模块

Pantheon 的 `drupal-composer-managed` 上游的 Drupal 站点使用集成 Composer（Integrated Composer）。当代码被推送时，Pantheon 会使用已提交的 `composer.lock` 运行 `composer install`，因此只需提交 `composer.json` 和 `composer.lock`。通过 Drupal 管理界面安装模块不会更新 `composer.json`，以这种方式添加的模块会在下一次构建时被移除。

1. 在 Pantheon 站点仪表板中，打开 `Dev` 标签页，选择 `Code`，并将连接模式设置为 `Git`。
2. 点击 `Clone with Git`，并在终端中运行克隆命令。
3. 在克隆的仓库中，添加模块并推送更改：

[inline-code-attrs-start title = '添加 FastComments 模块'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
composer install
composer require drupal/fcom
git add composer.json composer.lock
git commit -m "Add FastComments module"
git push origin master
[inline-code-end]

Dev 环境跟踪 `master` 分支。Pantheon 会运行 Composer 并将更改部署到 Dev。

#### 在 Dev 上启用并配置

使用 Terminus 启用模块，或在 Dev 站点上通过 `Extend`（`/admin/modules`）启用：

[inline-code-attrs-start title = '在 Dev 上启用模块'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus drush <site>.dev -- en fastcomments -y
[inline-code-end]

在 `Administration > Configuration > Content > FastComments`（`/admin/config/content/fastcomments`）中配置 Tenant ID、API Secret 和 SSO 模式，并将 `FastComments` 字段添加到内容类型。这些步骤，以及将 API Secret 存储在数据库之外的选项，在 [Drupal 指南](/guide-installation-drupal.html) 中有说明。

#### 部署到 Test 和 Live

1. 打开 `Test` 标签页，选择 `Deploys`，然后点击 `Deploy Code from Development to Test Environment`。
2. 打开 `Live` 标签页，选择 `Deploys`，然后点击 `Deploy Code from Test to Live Environment`。

部署仅移动代码。模块状态和模块配置存储在每个环境的数据库中。在 Test 和 Live 上启用并配置模块，或通过您的配置管理工作流部署配置：

[inline-code-attrs-start title = '在 Live 上启用模块'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus env:deploy <site>.test
terminus env:deploy <site>.live
terminus drush <site>.live -- en fastcomments -y
[inline-code-end]

#### Cron

该模块不使用 Drupal cron，因此 Pantheon 的每小时 cron 不会影响它。当页面被查看时，组件会在浏览器中从 FastComments 加载评论。

#### Webhook URL

模块的设置页面显示一个 webhook URL（`/fastcomments/webhook`），可在 [FastComments webhooks 页面](https://fastcomments.com/auth/my-account/manage-data/webhooks) 中配置，用于评论通知邮件。该 URL 是根据打开设置页面的环境的域名构建的。请使用站点的自定义域名在 Live 上打开设置页面，这样 webhook 会指向 Live 而不是 `pantheonsite.io` 域名。