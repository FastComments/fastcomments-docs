Agent 成本按 **token 计费**。每次 LLM 调用都会返回 token 数量，平台使用该模型的每 token 费率将其转换为美元美分，这些美分会计入 agent 和租户的预算。

### 计费内容

- **所有 LLM 调用**，包括产生零工具操作的调用（“agent 决定不做任何事”）。即使没有产生任何操作，推理费用也已支付。
- **Dry-run 调用**。Dry-run 是“不执行操作，但仍调用 LLM”——LLM 调用成本相同。参见 [Dry-Run Mode](#dry-run-mode)。
- **Replay 调用**。Replay 是针对历史评论的 dry-run 运行。它们消耗 token。参见 [Test Runs (Replays)](#test-runs-replays)。

### 不计费内容

- **从未产生 LLM 调用的触发器。** 在 LLM 之前被丢弃的情况（超出预算、被限流、范围不匹配、计费无效、循环预防）消耗零 token。参见 [Drop Reasons](#drop-reasons)。
- **工具分发。** 调用 `pin_comment` 或任何其他工具本身不消耗 token——只有 LLM 往返调用才消耗。
- **`search_memory`。** 它是只读的，不会产生自己的 LLM 往返调用。

### 每次运行的成本

单次 agent 运行可以多次调用 LLM——每次工具调用的结果都会反馈给模型，以便它可以调用另一个工具或结束。因此，一次运行中的 `tokensUsed` 是该运行中所有 LLM 往返调用的总和。

每次运行 token 成本的最大贡献因素：

- **较长的 [initial prompts](#personality-prompt) 和 [community guidelines](#community-guidelines)**——它们在每次运行中都会被输入。
- **[Context options](#context-options)**——线程上下文、用户历史记录、页面元数据。每一项都会增加 token。
- **评论文本本身**——长评论成本更高。
- **一次运行中的多次工具调用**——每个工具的结果消息都会发送回模型。
- **内存读取**——`search_memory` 最多返回 25 条记录（总内容上限为 8000 字符）。这些字节中的大部分会进入下一个提示词。

**Max Tokens Per Trigger**（默认 20,000）限制每次 LLM 调用的**响应**大小。它不限制输入大小。

### Token 到美分的转换

平台应用单一的每租户套餐费率（每 `flexLLMUnit` token 对应 `flexLLMCostCents`）。每 token 成本是套餐级别的，因此当 agent 迁移到 [更新的模型](#choosing-a-model) 时不会改变。[Run Detail View](#run-detail-view) 在运行完成后以您的货币显示每次运行的成本。

### 成本记录位置

每次运行都会记录其原始 token 数量和每次运行的成本。每日和每月总计会汇总到 [Analytics page](#analytics-page)。

### 如何查看成本

- **每次运行成本**：[Run Detail View](#run-detail-view) -> `Cost` 字段。
- **每日 / 每月汇总**：[Analytics page](#analytics-page) -> 预算使用量和每日成本图表。
- **每次操作成本**：同样在 Run Detail View 上，当 agent 的工具循环异常长时，可用于调优。

### 另请参阅

- [Choosing a Model](#choosing-a-model) - agent 运行所用的模型。
- [Context Options](#context-options) - 额外成本的来源。
- [Budgets Overview](#budgets-overview) - 防止成本失控的硬性上限。