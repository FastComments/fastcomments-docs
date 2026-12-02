可以通过 FastComments 小部件自定义页面，或在代码片段的配置对象中添加选项，来修改小部件的样式和行为，使其与您的网站相匹配。

有关可用选项，请参阅[自定义文档](/guide-customizations-and-configuration.html)。

要将已登录的 Craft 用户显示为评论作者，请使用 [FastComments Secure SSO](/guide-customizations-and-configuration.html#sso-secure)。SSO 验证哈希是使用您的 FastComments API 密钥计算的 HMAC-SHA256 哈希，因此必须在服务器端 PHP 代码中生成并传递给模板。请勿在浏览器 JavaScript 中计算该哈希，也不要在模板输出中暴露 API 密钥。