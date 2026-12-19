AI Agents 適用於 **Flex** 與 **Pro** 方案，以及已啟用該功能的 **Plus** 與 **Business** 方案帳戶。Creators 與 Mini 方案不包含此功能。

### 方案層級限制

每個方案層級設定：

- **預設的每日與每月預算上限。** 您可以針對每個 agent 調低此上限；調高帳戶層級的上限則需要更高的方案。請參閱 [Budgets Overview](#budgets-overview)。

確切數字顯示在[定價頁面](https://fastcomments.com/traffic-pricing)以及您帳戶的帳單頁面上。這些數字也會直接顯示在 agent 編輯表單中，因此您不必離開表單即可找到您的上限。

FastComments Pro 與 FastComments Business 包含每月 $200 的 AI 用量，FastComments Plus 則包含每月 $50。Flex 以每百萬 token $20 的費率計費。Agents 使用最新的 z.ai GLM 或 DeepSeek 模型（由您選擇），費率相同。

### 帳單必須有效

只有當租戶具有**有效的帳單資訊**時，AI Agents 才會執行。如果付款方式失效，所有 agents 將被暫停，且 AI Agents 頁面會顯示橫幅，指引具有 **Billing Admin** 角色的人員更新帳單資訊。帳單恢復後，agents 會自動恢復執行——不會重播或補發中斷期間觸發的觸發器。

這是一項硬性前提條件：token 支出會計入您的帳戶，因此平台在沒有有效付款方式的情況下不會發送任何 LLM 呼叫。

### 誰可以管理 agents

Agent 管理頁面受 **Customization Admin** 儀表板角色限制。**Comment Moderator Admins** 可以審核並決定核准（請參閱 [Approval Workflow](#approval-workflow)），但無法建立或編輯 agents。**Billing Admins** 無論是否具有 agent 存取權限，都會收到[預算警示電子郵件](#budget-alerts)。