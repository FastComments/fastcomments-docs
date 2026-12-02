WP Engine 默认将页面缓存 600 秒（10 分钟）（参见 [Manage Server and Browser Caching](https://wpengine.com/support/cache/)）。FastComments 组件在访问者的浏览器中渲染：缓存的 HTML 包含一个 `<div id="fastcomments-widget">` 元素和一个从 `cdn.fastcomments.com`（EU 账户为 `cdn-eu.fastcomments.com`）加载的脚本。对于未登录 WordPress 的访问者，页面中的组件配置仅标识文章本身，因此同一缓存页面可以提供给所有这些访问者。新评论无需清除缓存即可显示。

#### 激活后清除缓存

在插件激活之前缓存的页面，在其缓存条目过期之前仍包含主题原来的评论区。要立即更新它们，请在 FastComments 设置完成后清除一次缓存，可使用 [Manage Server and Browser Caching](https://wpengine.com/support/cache/) 中的任一方法：

- WordPress 管理后台：点击主菜单中的 `WP Engine` 选项卡，选择 `Caching`，然后点击 `Clear All Caches`。
- User Portal：在 `Sites` 页面上，点击环境名称，在左侧菜单（`Manage` 下方）中选择 `Cache`，然后选择 `Clear all caches`。

当 Edge Full Page Cache 启用时，`Clear All Caches` 也会清除它。

#### 已登录用户与 SSO

当插件的 SSO 选项启用时，每个页面都会包含针对当前已登录 WordPress 用户的 SSO 载荷。WP Engine 的默认缓存排除规则涵盖任何带有名称包含 `wordpress_` 且已设置值的 cookie 的请求，这包括 `wordpress_logged_in_` cookie，并且 WP Engine 声明[已登录用户的会话会绕过页面缓存](https://wpengine.com/support/cookies-and-php-sessions/)。因此，包含某个用户 SSO 载荷的页面不会提供给其他访问者。

同样的排除规则也适用于插件从设置页面发出的 REST API 请求，这些请求会附带管理员的登录 cookie 发送。

#### Edge Full Page Cache 与 CDN

Edge Full Page Cache（EFPC）会在 WP Engine 的网络上为使用 Global Edge Security 或 Advanced Network 的域名的页面 HTML 进行缓存。WP Engine 的文档指出，EFPC 不会遵循自定义的 cookie 排除规则，并且在 PHP 中生成个性化内容的页面（例如来自会员和 LMS 插件的页面）可能无法与之正常配合。如果该域名启用了 EFPC 且 FastComments SSO 已开启，请检查已登录页面是否会被共享：登录 WordPress 并打开一篇文章，然后在隐私浏览器窗口中打开同一篇文章。隐私窗口中的组件不应显示你为已登录状态。

WP Engine CDN 提供站点的静态资源。FastComments 脚本和组件的 API 请求发往 FastComments 服务器，而不是站点的域名，因此 WP Engine CDN 不会缓存它们。