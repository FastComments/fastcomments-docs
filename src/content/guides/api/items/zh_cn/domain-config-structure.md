`DomainConfig` 对象表示租户某个域名的配置。

`DomainConfig` 对象的结构如下：

[inline-code-attrs-start title = '域名配置结构'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface DomainConfig {
    /** 域名，而非 URL，例如 "fastcomments.com" 或 "www.example.com"。如果希望限制到子域名，可以包含子域名。最多 1000 个字符。 **/
    domain: string
    /** 发送邮件时使用的发件人名称（From-Name）。 **/
    emailFromName?: string
    /** 发送邮件时使用的发件人邮箱（From-Email）。请确保已设置 SPF，允许 mail.fastcomments.com 以此属性中使用的域名发送邮件。 **/
    emailFromEmail?: string
    /** 只读。对象的创建时间。 **/
    createdAt: string
    /** 与此域名关联的 logo。用于邮件中。请使用 HTTPS。 **/
    logoSrc?: string
    /** 与此域名关联的较小尺寸 logo。请使用 HTTPS。 **/
    logoSrc100px?: string
    /** 用于每封发送邮件页脚的退订 URL。必须是 https，并且位于你已配置的域名或其子域名上。支持 "[userId]" 变量。SSO 用户会直接链接到该地址。其他用户会先由 FastComments 执行退订，然后再重定向到该地址。参见下文“用于邮件自定义”。 **/
    footerUnsubscribeURL?: string
    /** 每封发送邮件中使用的邮件头。例如可用于设置与退订相关的邮件头以改善送达率。List-Unsubscribe 条目支持 "[userId]" 变量，且仅用于 SSO 用户。 **/
    emailHeaders?: Record<string, string>
    /** 禁用所有退订链接。不推荐，可能会影响送达率。 **/
    disableUnsubscribeLinks?: boolean
    /** DKIM 配置。 **/
    dkim?: DomainConfigDKIM
}
[inline-code-end]

[inline-code-attrs-start title = 'DKIM 配置结构'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface DomainConfigDKIM {
    /** DKIM 记录中的域名。 **/
    domainName: string
    /** 要使用的 DKIM 密钥选择器（key selector）。 **/
    keySelector: string
    /** 公钥，PEM 格式。在 GET 响应中返回。 **/
    publicKey: string
    /** @deprecated 不再在 API 响应中返回。为向后兼容，写入时仍可接受。 **/
    privateKey?: string
}
[inline-code-end]

### 用于身份验证

域名配置用于确定哪些网站可以为你的账户托管 FastComments 评论组件。这是一种基本的身份验证形式，这意味着添加或删除任何域名配置都可能影响你的 FastComments 安装在生产环境中的可用性。

除非有意禁用该域名，否则不要删除或更新当前正在使用的域名的 `Domain Config` 的 `domain` 属性。

这与在 [/auth/my-account/configure-domains](https://fastcomments.com/auth/my-account/configure-domains) 中移除域名的行为相同。

另请注意，从 `My Domains` 界面中移除域名时，也会删除通过该界面为该域名添加的所有相应配置。

### 用于邮件自定义

邮件页脚中的退订链接，以及许多邮件客户端提供的一键退订功能，都可以通过此 API 进行配置，分别通过定义 `footerUnsubscribeURL` 和 `emailHeaders` 实现。

`footerUnsubscribeURL` 也可以不通过 API 设置，而是在 [My Domains](https://fastcomments.com/auth/my-account/configure-domains) 页面的 **Show Advanced Options** 下，每个域名的 **Unsubscribe Page** 部分进行设置。

`footerUnsubscribeURL` 必须是一个 `https://` URL，其主机名是你已配置的域名之一或其子域名。例如，如果已配置 `example.com`，则 `https://example.com/unsubscribed` 和 `https://www.example.com/unsubscribed` 都是允许的。其他 URL 会被拒绝，并返回错误代码 `footer-unsubscribe-url-invalid`。

`footerUnsubscribeURL` 的行为取决于接收邮件的用户：

- **SSO 用户**会直接链接到你的 URL，其中 `[userId]` 会被替换为其 SSO 用户 ID。你的网站负责为其执行退订，例如通过 API 将 `SSOUser` 上的 `optedInNotifications` 设置为 `false`。
- **所有其他用户**（如访客评论者）会先链接到 FastComments，因为只有 FastComments 才能为其验证请求。FastComments 会先将其从所有评论通知邮件中退订，然后重定向到你的 URL，以便你可以在自己的网站上显示确认信息。无需登录。如果链接已过期，FastComments 会显示自己的错误页面，而不是进行重定向。

邮件客户端的一键退订对所有用户都持续有效。非 SSO 用户始终会获得 FastComments 的 `List-Unsubscribe` 和 `List-Unsubscribe-Post` 邮件头，即使 `emailHeaders` 定义了自己的邮件头也是如此，因为你的端点无法验证他们的请求。邮件客户端在后台发送一键退订请求，因此这些请求永远不会被重定向。

### 用于 DKIM

定义好 DKIM DNS 记录后，只需按照定义的结构，使用你的 DKIM 配置更新 DomainConfig 即可。