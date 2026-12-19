您的卡片被扣款的金额和时间，取决于您所使用的套餐类型。

### 固定套餐

当您开始固定套餐订阅（`Creators` 或 `Pro`，或在拥有这些套餐的账户上的 `Mini`、`Plus` 或 `Business`）时，第一个月或第一年的费用会在您点击 `Pay Now & Start Subscription` 时立即在浏览器中扣取。如果您的银行要求您确认付款，请在弹出的窗口中完成验证。只有付款成功后，订阅才会开始。

此后，订阅会在每月的同一天续订，如果您选择了 `Pay Annually`，则在每年的同一天续订，从您订阅的那天算起。续订费用会自动从存档的卡片上扣取，发票会发送到您的账单邮箱。您无需进行任何操作。

按年计费比按月计费便宜 15%。Flex 无法按年计费。

### Flex

Flex 按后付方式计费：您在一个日历月内使用服务，该月的发票会在月末（UTC 时间）生成并立即从您的卡片扣款。计费日期始终是每月的最后一天，无法更改。

发票仅涵盖该日历月。您注册当月的用量不会被计费，因此您的第一张发票最早在注册后的下一个月末生成。

如果您的用量低于 Flex 最低消费，发票上会出现一行 `FastComments Flex. (minimum ... /mo)`，将账单补足至最低金额。当前的最低消费金额显示在您的 [Billing Info](https://fastcomments.com/auth/my-account/billing-info) 页面和[定价页面](https://fastcomments.com/traffic-pricing)上。

您可以随时查看下一张发票的金额。`Next Invoice Amount` 显示在 [Billing Info](https://fastcomments.com/auth/my-account/billing-info) 页面上，完整的逐行明细显示在 [Billing Analytics](https://fastcomments.com/auth/my-account/analytics/billing) 页面上。计费内容的说明请参阅 [How Flex Usage Is Measured](#how-flex-usage-is-measured)。

### 保存卡片不会扣款

一旦您的账单设置完成，在不更改套餐的情况下保存或更新卡片绝不会产生扣款，除非您有未支付的发票。表单会显示 `You won't be charged now unless you change plans.`，卡片只是存储在 Stripe 中以供下一张发票使用。只有当您尚未设置有效账单时，表单才会显示 `Your card will be charged now.`，即便如此，Flex 账户也要到月末才会被扣款。您账户中的任何预付[额度](#credits)都会在卡片扣款之前先用于抵扣每张发票。

### 托管子账户

如果您的账户管理子账户（例如每个站点或环境一个，或白标租户），则只有父账户会被计费。每个子账户的用量会作为单独的行显示在父账户的 Flex 发票上，并以子账户的名称作为前缀，子账户共享父账户的付款方式和账单状态。