AI Agents 在 **Flex**、**Pro** 和 **Unlimited** 套餐中可用，拥有 **Plus** 和 **Business** 套餐的账户也可使用。Creators 和 Mini 套餐不包含此功能。

### 套餐级别限制

每个套餐级别设定：

- **默认的每日和每月预算上限。** 您可以为每个 Agent 降低这些上限；提高账户级别的上限需要使用上限更高的套餐。参见 [预算概览](#budgets-overview)。

具体数字显示在[定价页面](https://fastcomments.com/traffic-pricing)和您账户的账单页面上。它们也会内联显示在 Agent 编辑表单中，因此您无需离开表单即可找到您的上限。

FastComments Pro 和 FastComments Business 包含每月 $200 的 AI 使用额度，FastComments Plus 包含每月 $50。FastComments Unlimited 对 AI 使用量和 Agent 数量没有上限。Flex 按每百万 token $20 的费率计费。Agent 使用最新的 z.ai GLM 或 DeepSeek 模型（由您选择），费率相同。

### 账单必须有效

只有当租户拥有**有效的账单信息**时，AI Agents 才会运行。如果支付方式失效，所有 Agent 将被暂停，并且 AI Agents 页面会显示一个横幅，指引拥有 **Billing Admin** 角色的用户更新账单信息。账单恢复后，Agent 会自动恢复运行——不会重放或回填中断期间触发的触发器。

这是一个硬性前提条件：token 消耗会计入您账户的账单，因此平台在没有有效支付方式的情况下不会分发任何 LLM 调用。

### 谁可以管理 Agent

Agent 管理页面受 **Customization Admin** 仪表板角色限制。**Comment Moderator Admins** 可以审核并决定批准（参见 [审批工作流](#approval-workflow)），但不能创建或编辑 Agent。**Billing Admins** 无论是否拥有 Agent 访问权限，都会收到[预算提醒邮件](#budget-alerts)。