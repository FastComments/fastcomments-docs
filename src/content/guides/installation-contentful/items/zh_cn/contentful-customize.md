组件的样式和配置选项在[自定义文档](/guide-customizations-and-configuration.html)中有详细说明。

使用 Next.js 库时，配置选项作为 `FastComments` 组件的 props 传入。使用 VanillaJS 脚本时，它们被添加到传递给 `window.FastCommentsUI` 的对象中。许多选项也可以在 FastComments 账户的组件自定义页面上无需代码即可修改。

要将您网站的已登录用户显示为评论作者，请使用 [FastComments Secure SSO](/guide-customizations-and-configuration.html#sso-secure)。SSO 验证哈希是使用您的 FastComments API 密钥计算的 HMAC-SHA256 哈希，因此必须在服务器端代码（例如 Next.js 服务器组件）中生成并传递给组件。不要在浏览器 JavaScript 中计算它，也不要将 API 密钥包含在客户端代码中。