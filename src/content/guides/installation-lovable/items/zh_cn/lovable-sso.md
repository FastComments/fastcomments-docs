如果访客登录您的 Lovable 应用，Secure SSO 可以让他们使用应用账户发表评论。此时 `CommentWidget` 元素还会接收一个 `sso` prop，其中包含有关该用户的签名数据。其格式在 [Secure SSO 文档](/guide-customizations-and-configuration.html#sso-secure) 中有说明。

签名是使用您的 [FastComments API secret](https://fastcomments.com/auth/my-account/api-secret) 创建的 HMAC-SHA256 哈希。它必须在服务器代码中创建：

- 使用 TanStack Start 的较新 Lovable 应用，将服务器代码作为应用中的 server functions 运行。
- 较旧的 React 和 Vite 应用则将服务器代码作为 edge functions 运行。

不要将 API secret 放在组件中、任何其他在浏览器中运行的代码中，或项目聊天消息中。请在 Lovable 中的 `More` → `Secrets` 下添加它。不要将其存储在以 `VITE_` 开头的变量中，因为 Lovable 会将这些值包含在浏览器代码中。

添加名为 `FASTCOMMENTS_API_SECRET` 的 secret 后，在项目聊天中描述该功能：

[inline-code-attrs-start title = 'Secure SSO 提示词'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Add FastComments Secure SSO to the Comments component. Follow https://docs.fastcomments.com/guide-customizations-and-configuration.html#sso-secure

Create the SSO data in server code, for the user who is signed in on the server. Read the API secret from the project secret FASTCOMMENTS_API_SECRET. Return only userDataJSONBase64, verificationHash and timestamp to the browser. Never return the API secret.

Do not accept a user ID, email or name from the browser. Read them from the session on the server.

Pass the returned values to the comment widget in the sso prop. Create new SSO data each time the page is loaded, and do not store it.
[inline-code-end]

在发布之前请检查生成的代码。API secret 应仅在服务器代码中读取，用户应来自服务器端会话。如果某个函数对浏览器发送的用户详情进行签名，访客就可以冒充其他用户发表评论。