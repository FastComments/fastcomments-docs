Kinsta 在服务器级别缓存完整页面，启用 Edge Caching 后还会在 Cloudflare 的网络上缓存。FastComments 可以与这两种缓存协同工作，无需任何排除项或缓存规则。

#### 匿名访客

该插件会输出一个 `<div id="fastcomments-widget">` 元素和一个从 `cdn.fastcomments.com` 加载并调用 `FastCommentsUI` 的脚本。评论是在访客的浏览器中加载的，而不是渲染到 HTML 中。对于未登录 WordPress 的访客，页面中的小部件配置仅标识文章本身，因此同一个缓存页面可以提供给所有这些访客。新评论无需清除缓存即可显示。

#### 已登录用户和 SSO

当插件中启用 SSO 时，页面 HTML 会包含已登录 WordPress 用户的 SSO 载荷。Kinsta 不会向已登录用户提供缓存页面：

- Kinsta 的服务器缓存会检测 WordPress 的登录 Cookie，并对这些请求绕过缓存（[Kinsta：WordPress cookies 和 PHP sessions](https://kinsta.com/blog/wordpress-cookies-php-sessions/)）。
- Edge Caching 会在用户已登录的情况下绕过缓存（[Kinsta 文档：Edge Caching](https://kinsta.com/docs/wordpress-hosting/caching/edge-caching/)）。

因此，用户的 SSO 载荷永远不会存储在缓存页面中，也不会提供给其他访客。SSO 的设置在 [WordPress 指南](/guide-installation-wordpress.html)中有说明。

#### 清除缓存

在安装、配置或移除插件后，请清除缓存，以便缓存页面应用更改。缓存页面默认在 24 小时后过期。

- 在 MyKinsta 中，前往 `Sites > sitename > Caching > Server Caching` 并点击 `Clear cache`。如果启用了 Edge Caching，也请在 `Caching > Edge Caching` 下清除它，该操作只清除边缘缓存。
- 在 WordPress 仪表板中，点击管理工具栏中的 `Clear Caches`，或使用左侧导航中的 `Kinsta Cache` 页面。两者均由 Kinsta MU 插件提供，该插件由 Kinsta 安装在其网站上。
- 通过 SSH 使用 WP-CLI 时，运行 `wp kinsta cache purge --all`。

在 FastComments 仪表板中进行的小部件自定义不需要清除缓存，因为小部件是在浏览器中加载这些自定义设置的。