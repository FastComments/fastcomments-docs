Document360 的 `Private` 和 `Mixed` 读者访问设置控制谁可以打开文章。它们并不控制对文章评论的访问，因为评论存储在 FastComments 中。默认情况下，FastComments 中的评论数据是公开可用的。

本指南中的代码不会将已登录的 Document360 读者传递给 FastComments。私有知识库的读者与公开知识库的读者以相同的方式发表评论。

FastComments 可以通过单点登录（SSO）对评论者进行身份验证，并可以将评论的读取和写入限制为 SSO 用户。安全 SSO 需要一个为每个用户创建签名负载的服务器。FastComments 不为 Document360 提供现成的 SSO 集成。

请参阅 [SSO 文档](/guide-customizations-and-configuration.html#sso) 和 [要求 SSO 才能查看评论](/guide-customizations-and-configuration.html#sso-require-to-view-comments)。