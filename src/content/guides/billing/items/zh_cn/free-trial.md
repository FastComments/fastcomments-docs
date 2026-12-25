每个新账户都从 30 天免费试用开始。开始试用无需绑卡，在您保存付款方式之前不会产生任何费用。

### 试用限制

当您的账户没有有效的账单信息时，无论您选择了哪个套餐，都会适用试用限制，例如每月几百条评论。API 额度是例外：您将获得所选套餐的每月 API 额度，最高 50,000。您可以在 [账单分析](https://fastcomments.com/auth/my-account/analytics/billing) 页面查看具体数字以及接近限制的程度。如果达到限制，组件会显示 `This FastComments.com account has exceeded its limits.`

在 [账单信息](https://fastcomments.com/auth/my-account/billing-info) 页面保存付款方式后，试用限制会立即解除，并应用您所选套餐的限制。如果您需要在做出决定之前解除试用限制，请[联系支持团队](https://fastcomments.com/auth/my-account/help)。

### 自动添加的域名

在试用期间，当组件首次从新域名加载时，该站点会自动添加到您的账户中，因此您无需进行任何配置即可开始使用。每次发生这种情况时，您都会收到一封电子邮件，其中包含关闭此行为的链接。在 Flex 套餐上，一旦保存账单信息，此行为就会停止，因为额外的站点是计费的。参见 [多站点](/guide-multiple-sites.html#domain-limits)。

### 试用提醒

在试用进行到一半左右时，拥有 `Billing Admin` 权限的用户会收到一封提醒邮件。如果试用结束时仍未保存账单信息，提醒邮件将每三天发送一次，持续最多六十天。每封提醒邮件都包含退订链接，一旦您添加账单信息或取消订阅，提醒就会停止。

### 试用结束后

试用结束时不会自动扣费，因为账户中没有保存卡片。取而代之的是：

- 在试用结束后的前三十天内，组件继续正常工作，您的 API 额度保持不变。站点管理员会在组件中看到一条通知，提示账单信息已过期，评论将在六十天后被隐藏。访客不会看到该通知。
- 在此之后，评论将被隐藏，访客会看到 `This FastComments account's billing information is more than sixty days out of date.` API 额度降至每月 500。

在 [账单信息](https://fastcomments.com/auth/my-account/billing-info) 页面添加付款方式可立即解决这两个问题。您的数据会被保留，因此等待不会造成任何损失。

如果您选择的是 Flex 套餐，保存卡片时不会立即扣费。Flex 账单在每月最后一天开具，您注册当个自然月的使用量不会被计费，因此您最早的账单会在注册后的下一个月末到达。参见 [扣费时间](#when-you-are-charged)。