所有智能体均运行在最新的 z.ai GLM 模型上，在编辑表单的 **Model** 部分中显示为 **z.ai GLM (latest)**。无需选择，也无需手动更新。

### 新模型如何被采用

FastComments 每天都会检查是否有新的 GLM 版本发布。新版本会先经过测试，包括在垃圾信息判定和工具调用方面的测试，只有通过测试后智能体才会切换到该版本。您的提示词、工具和预算保持不变。

如果最新模型过载，运行可以回退到上一个 GLM 版本，而不是直接失败。

### 成本

每 token 的费率取决于您的套餐，而不是模型版本。智能体的[预算上限](#budgets-overview)以您账户的货币计价，[Run History](#run-history) 页面会在一次运行完成后显示该次运行的成本。

### 每次运行的 Token 数

模型的响应 token 用量会在每次触发时记录为 **tokensUsed**。它包含在 `trigger.succeeded` 和 `trigger.failed` 的 webhook 负载中（参见 [Webhook Payloads](#webhook-payloads)），并显示在 [Run Detail View](#run-detail-view) 中。用量取决于：

- 您包含的 [Context](#context-options) 数量——会话上下文、用户历史和页面元数据都会增加 token。
- 您的 [Initial prompt](#personality-prompt) 和 [Community guidelines](#community-guidelines) 的长度。
- 智能体在单次运行中调用的工具数量（每次工具调用及其结果都会往返于模型）。

**Max Tokens Per Trigger**（默认 20,000）是每次运行的上限，按智能体单独设置。

运行历史和分析数据会保留运行时记录的 token 和成本数字，因此当新模型被采用时，这些数字不会改变。