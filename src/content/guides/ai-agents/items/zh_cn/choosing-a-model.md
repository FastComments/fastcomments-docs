在编辑表单的 **Model** 部分选择模型：

- **z.ai GLM (latest)**（默认）运行于最新的 z.ai GLM 模型。
- **DeepSeek (latest)** 运行于最新的 DeepSeek Flash 模型。它通常更快，并且在我们的审核决策测试中表现与 GLM 相当。

两者均由 DeepInfra 托管，该公司不会使用您的数据进行训练。无需任何维护更新。

### 新模型如何被采用

FastComments 每天都会检查 GLM 和 DeepSeek 的新版本。新版本会先经过测试，包括垃圾信息决策和工具调用，只有通过测试后智能体才会切换到新版本。您的提示词、工具和预算保持不变。

如果模型过载，运行可以回退到另一个模型而不是失败：GLM 智能体回退到上一个 GLM 版本，DeepSeek 智能体回退到最新的 GLM。

### 成本

每 token 的费率取决于您的套餐，而不是模型版本。智能体的[预算上限](#budgets-overview)以您账户的货币计价，[Run History](#run-history) 页面会在运行完成后显示每次运行的成本。

### 每次运行的 Token 数

模型的响应 token 用量会在每次触发时记录为 **tokensUsed**。它包含在 `trigger.succeeded` 和 `trigger.failed` 的 webhook 负载中（参见 [Webhook Payloads](#webhook-payloads)），并显示在 [Run Detail View](#run-detail-view) 中。用量取决于：

- 您包含的[上下文](#context-options)多少 - 会话上下文、用户历史和页面元数据都会增加 token。
- 您的[初始提示词](#personality-prompt)和[社区准则](#community-guidelines)的长度。
- 智能体在单次运行中调用的工具数量（每次工具调用及其结果都会通过模型往返一次）。

**Max Tokens Per Trigger**（默认 20,000）是每次运行的上限，按智能体设置。

运行历史和分析会保留运行时记录的 token 和成本数据，因此当采用新模型时这些数字不会改变。