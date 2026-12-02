PressCACHE 是 Pagely 基于 NGINX 的页面缓存。FastComments 组件在访客的浏览器中渲染：缓存的 HTML 包含一个 `<div id="fastcomments-widget">` 元素和一个从 `cdn.fastcomments.com`（欧盟账户为 `cdn-eu.fastcomments.com`）加载的脚本。对于未登录 WordPress 的访客，页面中的组件配置仅标识文章，因此同一缓存页面可以提供给所有这些访客。新评论无需清除缓存即可显示。

#### 激活后清除缓存

在插件激活之前缓存的页面仍包含主题之前的评论区。当文章被修改或发布时，PressCACHE 会[自动清除相关页面](https://support.pagely.com/hc/en-us/articles/212827958-What-Is-PressCACHE-and-How-Does-It-Work)，但激活插件不会修改任何文章。在 FastComments 设置完成后，请按照 Pagely 的[清除说明](https://support.pagely.com/hc/en-us/articles/200236950-How-Do-I-Purge-All-the-Cached-Pages-Assets-for-My-Site)中的任一方法，一次性清除所有缓存页面：

- WordPress 管理后台：点击 `Pagely`，然后点击 `App Dashboard`，再按 `Purge All Caches + CDN`。
- Atomic 控制面板：点击左侧菜单中的 `Apps`，选择应用，点击应用名称下方的 CDN 图标，然后点击 `Purge Cache`。`Last Purged` 日期将更新为当前时间。
- 通过 SSH 使用 WP-CLI，在站点的主目录下执行（[Clearing Your WordPress Site's Cache with WP-CLI](https://support.pagely.com/hc/en-us/articles/360030638852-Clearing-Your-WordPress-Site-s-Cache-with-WP-CLI)）：

[inline-code-attrs-start title = '清除 Pagely 页面缓存和 CDN'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp pagely purge-nginx '*'
wp pagely purge-cdn
[inline-code-end]

#### 已登录用户和 SSO

当插件的 SSO 选项启用时，每个页面都会为已登录的 WordPress 用户包含一个 SSO 载荷。PressCACHE 不会向已登录 WordPress 的访客提供缓存页面（[What Is PressCACHE and How Does It Work](https://support.pagely.com/hc/en-us/articles/212827958-What-Is-PressCACHE-and-How-Does-It-Work)），因此包含某个用户 SSO 载荷的页面不会提供给其他访客。

Pagely 可以设置[自定义缓存键](https://support.pagely.com/hc/en-us/articles/26510177053339-Does-Pagely-Allow-Custom-Caching-Rules)，包括向已登录用户提供缓存页面的键。在启用 FastComments SSO 的情况下，请勿使用为已登录用户缓存页面的规则。

#### PressCDN

[PressCDN](https://support.pagely.com/hc/en-us/articles/360006614192-PressCDN) 提供站点的静态资源，例如 CSS、JavaScript、图片和字体。FastComments 脚本和组件的 API 请求发往 FastComments 服务器，而不是站点的域名，因此 PressCDN 不会缓存它们。