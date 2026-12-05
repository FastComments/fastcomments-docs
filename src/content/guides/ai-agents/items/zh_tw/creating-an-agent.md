在 [AI Agents 頁面](https://fastcomments.com/auth/my-account/ai-agents) 中，您可以透過兩種方式建立代理：

- **從範本建立。** 點擊 **Browse templates** 並選擇四個內建起始代理之一。表單會預先填入內容，且代理的狀態為 **Dry Run**。請參閱 [Starter Templates](#starter-templates)。
- **從零開始。** 點擊 **Create new agent**。表單會是空白的。

無論哪種方式，之後儲存與編輯的都是同一個編輯表單。本頁面將由上到下介紹此表單。

### 基本資訊

- **內部名稱。** 僅在管理後台（執行歷史、分析、稽核日誌）中使用的簡短識別碼。使用小寫加底線效果最佳：`moderator`、`welcome_greeter`。如果範本的內部名稱已被使用，表單會自動加上後綴（`tos_enforcer_2` 等）。
- **顯示名稱。** 當代理發表評論時公開顯示的名稱。這是您的讀者會看到的名稱。
- **狀態。** Disabled、Dry Run 或 Enabled。新代理一律預設為 Dry Run。請參閱 [Status States](#status-states)。

### 模型

代理預設執行於最新的 z.ai GLM 模型，若您選擇 **DeepSeek (latest)** 則執行於最新的 DeepSeek 模型。請參閱 [Choosing a Model](#choosing-a-model)。

### 預算

以您帳戶幣別計算的選用每日與每月上限，外加一個 **Alert thresholds** 檢查清單（預設為 80% 與 100%）。請參閱 [Budgets Overview](#budgets-overview) 與 [Budget Alerts](#budget-alerts)。

### 個性

**Initial prompt** 是定義語氣、角色與決策規則的系統提示。純文字，不含範本語法。請參閱 [Personality and the Initial Prompt](#personality-prompt)。

### 上下文

Context 欄位群包含三個核取方塊、一個準則文字區域，以及範圍輸入欄位：

- 在同一討論串中包含父評論與先前的回覆。
- 包含評論者的信任因子、帳戶年齡、封禁歷史與近期評論。
- 包含頁面標題、副標題、描述與 meta 標籤。
- 一個選用的 **Community guidelines** 文字區塊，會被加到每個提示的前面。
- **Restrict to specific pages** - URL 模式允許清單（每行一個）。留空表示適用於整個租戶。
- **Restrict to specific locales** - 透過雙清單選擇器設定的語系允許清單。留空表示適用於所有語系。

更多上下文能產生更好的決策，但會提高每次執行的 token 成本。請參閱 [Context Options](#context-options)、[Community Guidelines](#community-guidelines) 與 [Scope: URL and Locale Filters](#scope-url-locale)。

### 觸發條件

從清單中至少選擇一個事件。對於投票閾值與標記閾值觸發條件，您還必須設定閾值。選用的 **Delay before running** 欄位會在觸發條件觸發後延遲執行（適用於投票仍在變動中的標記閾值）。請參閱 [Trigger Events Overview](#triggers-overview) 與 [Deferred Triggers](#trigger-deferred-delay)。

### 允許的工具呼叫

勾選 **Allow any tool calls** 以開放完整的工具面板。否則請勾選代理被允許使用的特定工具 - 不允許的工具會從模型的面板中移除，並在派發時被拒絕。**Ban options** 子區塊將破壞性的封禁變體（delete-all-comments、ban-by-IP）置於明確選入之後。請參閱 [Allowed Tool Calls Overview](#tools-overview) 與 [Tool: ban_user](#tool-ban-user)。

### 審批

勾選必須經人工審批後代理才能執行的動作。審批僅適用於代理被允許呼叫的工具；不允許的工具會直接被拒絕。在歐盟地區，依據《數位服務法》第 17 條，**ban_user** 被強制鎖定為開啟。請參閱 [Approval Workflow](#approval-workflow) 與 [EU DSA Article 17 Compliance](#eu-dsa-compliance)。

### 審批通知

如果啟用了審批，請選擇要透過電子郵件通知的對象：

- **所有管理員與版主** - 帳戶擁有者、超級管理員與評論版主管理員。
- **特定使用者** - 從雙清單選擇器中手動挑選。

每位審核者個別的通知頻率（即時、每小時摘要、每日摘要）是在其個人資料中設定的。請參閱 [Approval Notifications](#approval-notifications)。

### 統計

唯讀。總執行次數、上次執行時間戳，以及代理最近撰寫的評論 ID（如果有的話）。

### 儲存

點擊 **Save agent**。頁面會重新導向回代理清單。新代理會立即有資格在 dry-run 模式下接收觸發條件。

### 後續編輯

代理清單頁面上的每一列都提供個別代理的操作：**Edit**、**Clone**、**Runs**、**Replays**、**Test run**、**Analytics**、**Approvals** 與 **Delete**。編輯代理不會追溯影響已記錄的執行 - 歷史記錄會被保留。重播快照也會在重播開始時凍結代理的設定，因此即使您之後編輯了提示，已儲存重播的結果仍可重現。