所有代理皆運行於最新的 z.ai GLM 模型，在編輯表單的 **Model** 區段中顯示為 **z.ai GLM (latest)**。您無需選擇或自行更新。

### 新模型如何被採用

FastComments 每天檢查是否有新的 GLM 版本。新版本會先經過測試，包括垃圾訊息判斷與工具呼叫，只有通過測試後代理才會切換至該版本。您的提示詞、工具與預算保持不變。

如果最新模型負載過高，執行可以退回使用前一個 GLM 版本，而不是直接失敗。

### 成本

每個 token 的費率取決於您的方案，而非模型版本。代理的 [budget caps](#budgets-overview) 以您帳戶的貨幣計價，且 [Run History](#run-history) 頁面會在執行完成後顯示每次執行的成本。

### 每次執行的 Token 數

模型的回應 token 用量會在每次觸發時記錄為 **tokensUsed**。它包含在 `trigger.succeeded` 與 `trigger.failed` 的 webhook 負載中(參見 [Webhook Payloads](#webhook-payloads)),並顯示於 [Run Detail View](#run-detail-view)。用量取決於:

- 您包含多少 [Context](#context-options) - 討論串上下文、使用者歷史記錄與頁面中繼資料都會增加 token。
- 您的 [Initial prompt](#personality-prompt) 與 [Community guidelines](#community-guidelines) 有多長。
- 代理在單次執行中呼叫多少工具(每次工具呼叫及其結果都會往返於模型之間)。

**Max Tokens Per Trigger**(預設 20,000)是每次執行的上限，以每個代理分別設定。

執行歷史與分析會保留執行當下記錄的 token 與成本數字，因此當新模型被採用時，這些數字不會改變。