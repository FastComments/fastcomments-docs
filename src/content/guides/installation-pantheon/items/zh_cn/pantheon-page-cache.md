Pantheon 的 Global CDN 会缓存完整页面。FastComments 无需任何缓存规则或排除项即可与其配合使用，在 WordPress 和 Drupal 上均是如此。

#### 匿名访客

WordPress 插件和 Drupal 模块会输出一个容器元素和一个从 `cdn.fastcomments.com` 加载并调用 `FastCommentsUI` 的脚本。评论是在访客的浏览器中加载的，而不是渲染到 HTML 中。页面中的小部件配置对每个页面的所有匿名访客都是相同的，因此缓存页面对所有匿名访客都是正确的，并且新评论无需清除缓存即可显示。

Drupal 模块还会在其输出中添加 `user` 缓存上下文和 `config:fastcomments.settings` 缓存标签，因此 Drupal 自身的渲染缓存会按用户区分小部件，并在模块设置保存时使其失效。

#### 已登录用户和 SSO

启用 SSO 后，页面 HTML 中会包含已登录用户的 SSO 载荷。Global CDN 不会缓存携带会话 Cookie 的请求。Pantheon 的缓存清除 Cookie 模式列表包括（[Pantheon 文档：使用 Cookie](https://docs.pantheon.io/cookies)）：

- `S+ESS[a-z0-9]+`，匹配 Drupal 的 `SESS` 和 `SSESS` 会话 Cookie。
- `wordpress[A-Za-z0-9_]*`，匹配 WordPress 的 `wordpress_logged_in_` Cookie。

来自已登录用户的请求会绕过缓存，因此 SSO 载荷永远不会被存储在缓存页面中，也不会被提供给其他访客。该 Cookie 列表由 Pantheon 为整个平台设置，无法按站点更改。

#### 清除缓存

在某个环境上启用、配置或移除 FastComments 后，请清除该环境的缓存：

- 在站点仪表板中，打开该环境并点击 `Clear Caches`。这将清除该环境的缓存和 Global CDN。
- 使用 Terminus：

[inline-code-attrs-start title = '清除实时缓存'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus env:clear-cache <site>.live
[inline-code-end]

从仪表板部署到 Live 时，`Clear Caches` 选项会作为部署的一部分清除缓存。在 FastComments 仪表板中进行的小部件自定义无需清除缓存，因为小部件是在浏览器中加载它们的。