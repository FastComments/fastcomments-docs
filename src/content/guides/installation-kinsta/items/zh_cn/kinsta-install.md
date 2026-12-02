Kinsta 网站使用标准的 WordPress 插件安装程序。MyKinsta 可以更新、启用和停用已安装的插件，但新插件需要从 WordPress 安装。

#### 从 WordPress 安装

1. 登录网站的 WordPress 后台。
2. 进入 `Plugins > Add New` 并搜索 `FastComments`。
3. 点击 `Install Now`，然后点击 `Activate`。

该插件也可以从 [wordpress.org/plugins/fastcomments](https://wordpress.org/plugins/fastcomments/) 下载，并通过 `Plugins > Add New > Upload Plugin` 上传。

FastComments 不在 Kinsta 的[被禁用和不兼容插件列表](https://kinsta.com/docs/wordpress-hosting/wordpress-plugins-themes/wordpress-banned-incompatible-plugins/)中，因此 Kinsta 不会阻止其安装。

#### 运行设置

在 WordPress 左侧导航中点击 `FastComments` 并按照设置步骤操作。设置过程会创建或连接您的 FastComments 账户，询问账户是否托管在欧盟，并可以上传现有的 WordPress 评论。相关步骤在 [WordPress 指南](/guide-installation-wordpress.html)中有描述。

请在承载网站当前评论的正式环境上运行设置。在 Kinsta 暂存环境上测试之前，请参阅 `Staging Environments and Domains`。

#### 网络要求

插件发出的所有请求都是从 Kinsta 服务器到 `fastcomments.com` 的出站 HTTPS 请求，对于欧盟账户则是到 `eu.fastcomments.com`。插件在 `/wp-json/fastcomments/v1/api/` 下的 REST 路由由插件的管理页面使用，并且需要管理员权限。无需任何入站防火墙规则或 Kinsta 配置更改。