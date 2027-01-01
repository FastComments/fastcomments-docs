本指南中的代码片段不会将 FastComments 连接到 Softr 用户账户。已登录 Softr 应用的访客不会自动登录 FastComments。

Softr 为自定义代码提供了一个 `window.logged_in_user` 对象的文档，其中包含 `softr_user_email` 和 `softr_user_full_name` 属性。这些值是在浏览器中读取的，并不能证明访客的身份。

要安全地连接用户账户，需要使用单点登录（SSO），其载荷必须在服务器上进行签名。请参阅 [SSO 文档](/guide-customizations-and-configuration.html#sso)。

不要将 FastComments API 密钥放在自定义代码块中。该块中的代码会被发送到页面每位访客的浏览器。