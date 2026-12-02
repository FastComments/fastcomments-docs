在 WordPress 管理后台，进入 `Plugins > Add Plugin`，搜索 `FastComments`，点击 `Install Now`，然后点击 `Activate`。该插件也可以从 [wordpress.org](https://wordpress.org/plugins/fastcomments/) 下载，并通过 `Plugins > Add Plugin > Upload Plugin` 上传。

激活后，在管理菜单中点击 `FastComments`。设置过程会询问您的账户是否位于欧盟，将网站连接到 FastComments 账户，并可以上传网站现有的 WordPress 评论。请保持设置页面打开，直到上传完成。每个设置步骤，以及审核、通知和 SSO，都在 [WordPress 指南](/guide-installation-wordpress.html) 中有说明。

#### Pagely 插件政策

FastComments 不在 Pagely 的[禁止插件列表](https://support.pagely.com/hc/en-us/articles/201255990-Which-Plugins-and-Themes-Are-Allowed)中。

Pagely 会[自动更新 WordPress 插件](https://support.pagely.com/hc/en-us/articles/200237360-How-Does-Pagely-Handle-WordPress-Core-Plugin-Updates)，因此 FastComments 插件的新版本无需手动更新即可安装。

#### 网络要求

插件与 FastComments 之间的所有通信都是从 WordPress 服务器到 `fastcomments.com`（欧盟账户则为 `eu.fastcomments.com`）的出站 HTTPS 请求。评论由 WordPress 服务器轮询 FastComments 同步回 WordPress，因此 FastComments 不会向网站发起入站连接。Pagely 仅对[来自外部系统的入站连接](https://support.pagely.com/hc/en-us/articles/25637195445019-Does-Pagely-Support-Custom-Scripts-Using-API-Connections-to-Connect-to-Our-External-CRM)要求提交支持工单并在其 WAF 中添加 IP 白名单条目，因此 FastComments 无需向 Pagely 支持提交请求。