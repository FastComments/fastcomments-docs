尚未加入 itslearning 应用库的 LTI 1.3 工具需要由 itslearning 进行注册。itslearning 的开发者文档描述了两种途径：

- 应用库注册。当有共同客户提出请求时，itslearning 会将工具添加到其全局应用库中。该请求需通过您当地的 itslearning 办事处提交。
- 仅站点注册。仅为您自己的站点注册自己的应用的功能，可由您当地的 itslearning 支持团队开通。

联系您的 itslearning 支持联系人，为 FastComments 申请上述途径之一，并提供以下值。

#### FastComments 工具配置

itslearning 会向工具提供商索取以下值：

| itslearning 字段 | FastComments 值 |
|---|---|
| Login URI | `https://fastcomments.com/lti/v1p3/login` |
| Redirection URI | `https://fastcomments.com/lti/v1p3/launch` |
| Target Link URI | `https://fastcomments.com/lti/v1p3/launch` |
| Public key (JWK Set URI) | `https://fastcomments.com/lti/v1p3/jwks` |

#### 隐私级别

itslearning 中工具的隐私级别默认为 Anonymous（匿名）。请申请一个会发送用户姓名和电子邮件的隐私级别。FastComments 使用姓名作为评论者的显示名称，并使用电子邮件发送通知。当未发送姓名时，评论者将显示为 "LMS User"。

#### Deployment ID

itslearning 可以为每个客户站点生成一个 Deployment ID，也可以为该工具使用一个全局的 Deployment ID。请为您的站点申请一个 Deployment ID。

#### itslearning 返回的值

注册完成后，itslearning 会提供：

- Client ID
- Issuer
- Authentication URL
- OAuth2 Access Token URL
- Public JWK Set URL
- Deployment ID

请保存这些值，以便在下一步中使用。