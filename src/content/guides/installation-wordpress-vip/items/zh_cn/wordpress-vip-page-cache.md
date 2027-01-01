WordPress VIP 页面缓存默认将 `200` 响应缓存 30 分钟（[Default page cache responses](https://docs.wpvip.com/caching/page-cache/default-responses/)）。FastComments 组件在访客的浏览器中渲染：缓存的 HTML 包含一个 `<div id="fastcomments-widget">` 元素和一个从 `cdn.fastcomments.com` 加载的脚本（欧盟账户使用 `cdn-eu.fastcomments.com`）。对于未登录 WordPress 的访客，页面中的组件配置仅标识文章本身，因此同一缓存页面可以提供给所有这些访客。新评论无需清除缓存即可显示。

#### 已登录用户与 SSO

当插件的 SSO 选项启用时，每个页面都会包含针对当前已登录 WordPress 用户的 SSO 负载。已登录 WordPress 用户的请求会绕过页面缓存，因此包含某个用户 SSO 负载的页面不会被提供给其他访客。

同样的规则也适用于插件的设置页面及其 REST API 请求，这些请求会附带管理员的登录 Cookie 发送。

#### 设置完成后清除缓存

在 FastComments 设置完成之前缓存的页面，在其缓存条目过期之前仍会显示主题之前的评论区。要立即更新特定页面，请使用以下[页面缓存清除工具](https://docs.wpvip.com/how-tos/flush-the-page-cache/)之一：

- WordPress 管理工具栏：登录后打开文章并点击 `Purge Page Cache`。
- WordPress 后台：前往 `VIP > Purge Cache`，选择 `Purge a specific URL`，并输入完整 URL。
- VIP 控制台：选择环境，前往 `Performance > Cache`，输入最多 4,000 个 URL（每行一个），然后选择 `Purge`。
- VIP-CLI：将 URL 传递给 `cache purge-url`：

[inline-code-attrs-start title = '使用 VIP-CLI 清除文章缓存'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
vip @<app>.<env> cache purge-url https://example.com/first-post/ https://example.com/second-post/
[inline-code-end]

`VIP > Purge Cache` 还提供清除整个站点缓存的选项。WordPress VIP 警告说，全站清除可能导致临时的不稳定和性能问题。不使用它时，缓存页面会在 30 分钟内自动更新。