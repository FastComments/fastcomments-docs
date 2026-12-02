在 WordPress 管理后台，进入 `Plugins > Add Plugin`，搜索 `FastComments`，点击 `Install Now`，然后点击 `Activate`。该插件也可以从 [wordpress.org](https://wordpress.org/plugins/fastcomments/) 下载，并通过 `Plugins > Add Plugin > Upload Plugin` 上传。

激活后，在管理菜单中点击 `FastComments`。设置过程会询问您的账户是否位于欧盟，将站点连接到 FastComments 账户，并可以上传站点现有的 WordPress 评论。请保持设置页面打开，直到上传完成。每个设置步骤，以及审核、通知和 SSO，均在 [WordPress 指南](/guide-installation-wordpress.html) 中有说明。

#### WP Engine 插件政策

FastComments 不在 WP Engine 的[禁用插件列表](https://wpengine.com/support/disallowed-plugins/)中。WP Engine 声明该列表是禁用插件的唯一权威来源。

#### 网络要求

插件与 FastComments 之间的所有通信均为从 WordPress 服务器到 `fastcomments.com`（欧盟账户则为 `eu.fastcomments.com`）的出站 HTTPS。评论通过 WordPress 服务器轮询 FastComments 同步回 WordPress，因此 FastComments 不会向站点发起入站连接。

插件的设置页面会调用站点上 `/wp-json/fastcomments/v1/api/` 下的仅管理员可访问的 REST API 路由，请求形式为 `/index.php?rest_route=/fastcomments/v1/api/...`。这些路由仅接受来自已登录管理员的请求。