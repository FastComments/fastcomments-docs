在編輯表單的 **Model** 區段中選擇模型：

- **z.ai GLM (latest)** 是預設選項，執行於最新的 z.ai GLM 模型。
- **DeepSeek (latest)** 執行於最新的 DeepSeek Flash 模型。它通常更快，而且在我們的審核決策測試中表現與 GLM 相當。

兩者皆由 DeepInfra 託管，該公司不會使用您的資料進行訓練。您無需進行任何更新維護。

### 新模型如何被採用

FastComments 每天都會檢查 GLM 和 DeepSeek 的新版本。新版本會先經過測試，包括垃圾訊息決策和工具呼叫，只有通過測試後代理才會切換到新版本。您的提示詞、工具和預算保持不變。

如果模型過載，執行可以回退到另一個模型而不是失敗：GLM 代理回退到前一個 GLM 版本，DeepSeek 代理回退到最新的 GLM。

### 成本

每個 token 的費率取決於您的方案，而不是模型版本。代理的[預算上限](#budgets-overview)以您帳戶的貨幣計價，而 [Run History](#run-history) 頁面會在執行完成後顯示每次執行的成本。

### 每次執行的 Token

模型的回應 token 用量會在每次觸發時記錄為 **tokensUsed**。它包含在 `trigger.succeeded` 和 `trigger.failed` webhook 負載中（請參閱 [Webhook Payloads](#webhook-payloads)），並顯示在 [Run Detail View](#run-detail-view) 中。用量取決於：

- 您包含多少[上下文](#context-options) - 討論串上下文、使用者歷史記錄和頁面中繼資料都會增加 token。
- 您的[初始提示詞](#personality-prompt)和[社群準則](#community-guidelines)的長度。
- 代理在單次執行中呼叫的工具數量（每次工具呼叫及其結果都會透過模型往返處理）。

**Max Tokens Per Trigger**（預設 20,000）是每次執行的上限，按代理設定。

執行歷史記錄和分析會保留執行當時記錄的 token 和成本數字，因此當採用新模型時，這些數字不會改變。