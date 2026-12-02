在 Pantheon 上，代码只能在 Dev 环境（以及 Multidev 环境）中添加或修改。Test 和 Live 环境通过部署接收代码，其代码是只读的。从 WordPress 仪表盘安装插件仅在 SFTP 连接模式下的 Dev 环境中有效。如果 WordPress 要求输入 FTP 凭据，则说明环境或连接模式有误。

#### 在 Dev 上安装

1. 在 Pantheon 站点仪表盘中，打开 `Dev` 标签页，选择 `Code`，并将连接模式设置为 `SFTP`。
2. 点击 `Site Admin` 打开 Dev 环境的 WordPress 仪表盘。
3. 前往 `Plugins > Add New`，搜索 `FastComments`，然后点击 `Install Now`。
4. 返回站点仪表盘，检查待处理的更改，输入提交信息，然后点击 `Commit`。

该插件也可以从 [wordpress.org/plugins/fastcomments](https://wordpress.org/plugins/fastcomments/) 获取。基于 Pantheon 的 `wordpress-composer-managed` 上游的站点则改用 Composer 添加插件，从站点 `composer.json` 中配置的 WordPress.org 镜像（WPackagist 或 WP Packages）获取。

#### 部署到 Test 和 Live

1. 打开 `Test` 标签页，选择 `Deploys`，然后点击 `Deploy Code from Development to Test Environment`。
2. 打开 `Live` 标签页，选择 `Deploys`，然后点击 `Deploy Code from Test to Live Environment`。

插件的激活状态存储在数据库中，而每个环境都有自己独立的数据库。请在每个需要使用 FastComments 的环境中，从该环境 WordPress 仪表盘的 `Plugins` 页面激活插件。

使用 Terminus 执行相同的步骤：

[inline-code-attrs-start title = '使用 Terminus 安装和部署'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus connection:set <site>.dev sftp
terminus wp <site>.dev -- plugin install fastcomments
terminus env:commit <site>.dev --message="Install FastComments"
terminus env:deploy <site>.test
terminus env:deploy <site>.live
terminus wp <site>.live -- plugin activate fastcomments
[inline-code-end]

#### 在 Live 上运行设置

在 Live 站点的 WordPress 左侧导航中点击 `FastComments`，并按照设置步骤操作。Live 数据库保存着站点当前的评论，因此请在该环境中运行设置，以便将评论上传到 FastComments。设置步骤在 [WordPress 指南](/guide-installation-wordpress.html) 中有说明。

#### 网络要求

插件发出的所有请求都是从 Pantheon 到 `fastcomments.com` 的出站 HTTPS 请求，对于欧盟账户则是到 `eu.fastcomments.com`。插件位于 `/wp-json/fastcomments/v1/api/` 下的 REST 路由由插件的管理页面使用，并且需要管理员权限。