有时 FastComments 需要向您的用户发送电子邮件，尤其是在您没有使用 Secure SSO 的情况下。

例如，在用户首次评论时验证其帐户或活动。FastComments
还会向他们发送评论回复的通知。

当 FastComments 向您的用户发送电子邮件时，我们将使用默认的发件人名称和邮箱：`FastComments Robot` 和 `noreply@fastcomments.com`。

我们还会在这些邮件的页脚中使用我们自己的徽标。

如果您使用的是 FastComments Flex、Pro 或 Unlimited 版本，所有这些都可以通过“我的域名页面”按域名进行自定义：

[app-screenshot-start url='/auth/my-account/configure-domains'; selector = '.content form'; alt='按域名自定义的电子邮件设置表单，包含发件人名称、发件人邮箱和徽标上传字段'; title='自定义发件人名称、邮箱和徽标' app-screenshot-end]

自定义电子邮件中显示的徽标时，请确保上传的尺寸与您希望在电子邮件页脚中显示的尺寸一致。

### 自定义 `From Domain` 时

如果您自定义了 `From Domain`，电子邮件服务商和客户端需要知道 FastComments 已获得代表您发送电子邮件的授权。否则，
定义了 `From Domain` 但不执行以下步骤，很可能导致电子邮件进入垃圾邮件文件夹。

#### 1. 设置 SPF

为了让 FastComments 能够以您的域名安全地发送电子邮件，请确保添加一条允许我们这样做的 SPF 记录。

请确保存在 SPF 记录，允许 `mail.fastcomments.com` 和 `sib.fastcomments.com` 以您的域名发送邮件。

有关如何操作的更多信息，请参见：https://mailtrap.io/blog/multiple-spf-records/

#### 2. 设置 DKIM

除了 SPF 之外，您还应该设置 DKIM。DNS 配置就绪后，您可以在域名配置页面点击“显示高级选项”
来查看每个域名的 DKIM 设置。

您也可以[调用 API](/guide-api.html#domain-config-structure) 来设置 DKIM 配置。

### 退订链接

使用 SSO 时，电子邮件和通知中使用的退订功能可以[通过 DomainConfigs API](/guide-api.html#domain-config-structure) 进行自定义。

### 电子邮件链接混淆

如果您的网站域名信誉导致通知邮件进入垃圾邮件文件夹，您可以将“查看评论”按钮通过 `fastcomments.com` 进行路由，而不是直接链接到您的页面。邮箱服务提供商会根据目标地址的信誉对邮件正文中的每个链接进行评分，因此当您的域名被标记时，即使您的发送设置非常干净，裸链接也会增加垃圾邮件评分。

在“我的域名”页面的“显示高级选项”下的“电子邮件链接混淆”部分启用此功能。该设置为按域名生效。

启用后，提及、回复、新评论、订阅页面、个人资料评论和摘要电子邮件中的链接将被重写为短令牌，点击后重定向到原始页面。目标地址与您的租户绑定：重定向仅转发到主机与您配置的域名之一匹配的 URL，并且令牌会在 30 天后自动过期。

点击后的体验保持不变。读者仍会进入您的页面，并且评论会滚动到可见位置。