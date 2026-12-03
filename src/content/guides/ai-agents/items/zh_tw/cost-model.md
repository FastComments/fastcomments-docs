代理成本是**以 token 計算**的。每次 LLM 呼叫都會回傳 token 數量，平台會依據該模型的每 token 費率將其換算為美元美分，並向代理與租戶的預算計費。

### 計費項目

- **所有 LLM 呼叫**，包括產生零個工具動作的呼叫(「代理決定不做任何事」)。即使沒有產生任何動作，推論費用仍需支付。
- **Dry-run 呼叫**。Dry-run 是「不執行動作,但仍呼叫 LLM」- LLM 呼叫的成本相同。請參閱 [Dry-Run Mode](#dry-run-mode)。
- **Replay 呼叫**。Replay 是針對歷史留言執行的 dry-run。它們會消耗 token。請參閱 [Test Runs (Replays)](#test-runs-replays)。

### 不計費項目

- **從未產生 LLM 呼叫的觸發。** 在 LLM 之前就被丟棄的情況(超出預算、被限流、範圍不符、計費無效、防止循環)成本為零 token。請參閱 [Drop Reasons](#drop-reasons)。
- **工具分派。** 呼叫 `pin_comment` 或任何其他工具本身不會消耗 token - 只有 LLM 的往返過程才會。
- **`search_memory`。** 它是唯讀的,不會產生自己的 LLM 往返過程。

### 每次執行的成本

單次代理執行可能會多次呼叫 LLM - 每個工具呼叫的結果都會回饋給模型,讓它可以再呼叫另一個工具或結束。因此,一次執行的 `tokensUsed` 是該次執行中所有 LLM 往返過程的總和。

每次執行 token 成本的最大貢獻因素:

- **冗長的 [initial prompts](#personality-prompt) 與 [community guidelines](#community-guidelines)** - 它們在每次執行時都會被送入。
- **[Context options](#context-options)** - 討論串上下文、使用者歷史、頁面中繼資料。每一項都會增加 token。
- **留言文字本身** - 長留言成本更高。
- **單次執行中的多次工具呼叫** - 每個工具的結果訊息都會送回給模型。
- **記憶讀取** - `search_memory` 最多回傳 25 筆記錄(總內容上限 8000 字元)。這些位元組大多會進入下一個提示詞。

**Max Tokens Per Trigger**(預設 20,000)限制每次 LLM 呼叫的**回應**大小。它不會限制輸入大小。

### Token 換算為美分

平台套用單一的每租戶方案費率(每 `flexLLMUnit` tokens 對應 `flexLLMCostCents`)。每 token 成本是方案層級的,因此當代理切換到[較新的模型](#choosing-a-model)時不會改變。[Run Detail View](#run-detail-view) 會在執行完成後以您的貨幣顯示每次執行的成本。

### 成本記錄位置

每次執行都會記錄其原始 token 數量與每次執行的成本。每日與每月總計會彙總到 [Analytics page](#analytics-page)。

### 如何查看成本

- **每次執行的成本**:[Run Detail View](#run-detail-view) -> `Cost` 欄位。
- **每日 / 每月彙總**:[Analytics page](#analytics-page) -> 預算使用量與每日成本圖表。
- **每個動作的成本**:同樣在 Run Detail View 上,當代理的工具循環異常冗長時,對調整很有用。

### 另請參閱

- [Choosing a Model](#choosing-a-model) - 代理執行所用的模型。
- [Context Options](#context-options) - 額外成本的來源。
- [Budgets Overview](#budgets-overview) - 防止成本失控的硬性上限。