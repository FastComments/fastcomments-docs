一旦管理員將 FastComments 註冊為 LTI 1.3 Advantage 工具並核准機構政策後，講師即可透過標準的 Blackboard 放置點將其加入課程。Ultra Course View 與 Original Course View 的確切步驟有所不同，因此以下兩者皆會說明。

#### Ultra Course View

自 2026 年起，Ultra Course View 是 Blackboard Learn SaaS 的預設介面。

1. 開啟課程並前往 **Course Content** 頁面。
2. 將滑鼠懸停或點按您希望留言串出現的大綱位置，然後點擊紫色的 **+**（新增內容）按鈕。
3. 選擇 **Content Market**。Content Market 面板會列出貴機構所有已核准的 LTI 工具與 Building Block 放置點。
4. 找到 **FastComments** 圖塊並點擊它。Blackboard 會在您開啟 **+** 選單的位置建立一個內容項目。
5. 對於個人預設未開啟 **Hide from students** 的講師，該項目預設會以「對學生可見」的項目形式出現在大綱中。若您的預設值為 **Hidden**，則該項目會以隱藏狀態建立，您可以在準備好時於項目列上切換可見性選擇器。
6. 若要重新命名項目，請點擊大綱中的標題並輸入新名稱。學生在大綱中看到的標題與 FastComments 留言串識別碼無關，因此隨時重新命名都是安全的。

如果您沒有看到 **Content Market** 選項，表示貴機構已隱藏該放置點。您也可以透過同一個 **+** 選單中 **LTI Tools** 群組下的 **More tools** 進入相同的選擇器。

#### Original Course View

Original Course View 在 Learn SaaS 中仍然受支援，並且在 Q4 2024 CU 發行版本線上的自架 Learn 9.1 網站中仍是主要體驗。

1. 開啟課程並進入 **Content Area**（例如課程選單中預設的 **Information** 或 **Content** 區域）。
2. 使用頁面右上角的切換開關開啟 **Edit Mode**。
3. 在動作列中點擊 **Build Content**。
4. 在 **Learning Tools** 子選單下，點擊 **FastComments**。在管理員註冊工具後，Learning Tools 子選單會由 LTI 1.3 工具放置點填入。如果您沒有看到它，請參閱下方的疑難排解章節。
5. 在 **Create FastComments** 表單中，設定：
   - **Name**：學生在內容區域中看到的標籤。
   - **Description**：顯示在嵌入式留言串上方的選填文字。
   - **Permit Users to View this Content**：是/否可用性切換開關。
   - **Track Number of Views**：如果您想要 Blackboard 的每個項目檢視統計，請啟用此選項。FastComments 會獨立執行自己的分析。
   - **Date and Time Restrictions**：選填的 **Display After** / **Display Until** 時間範圍。
6. 提交。該工具會以可點擊項目的形式出現在內容區域中。

#### 在項目或文件內嵌入

在兩種課程檢視中，講師都可以透過內容編輯器的 LTI Advantage 按鈕，將 FastComments 內嵌在 Item、Document 或任何富文字欄位的內文中。

Ultra Course View：

1. 建立或編輯 **Document**。
2. 在文件內文中您希望留言串出現的位置點擊 **Add content**。
3. 在編輯器工具列中，開啟 **Insert content** 選單並點擊 **Content Market**（LTI Advantage / Deep Linking 的進入點）。
4. 選擇 **FastComments**。FastComments 會詢問留言風格：保留 **Comments**，或選擇 **Collab Chat**（或 **Collab Chat + Comments**）並貼上閱讀內容。點擊 **Add**，Blackboard 會在游標位置的文件內文中插入一個嵌入式區塊。請參閱 [Commenting Styles](#lti-commenting-styles)。
5. 儲存文件。學生捲動經過時，會看到留言串以內嵌方式呈現。

Original Course View：

1. 編輯任何具有富文字內文的項目。
2. 在內容編輯器工具列中，點擊 **Add Content** 加號圖示並選擇 **Content Market**（在較舊的 Q4 2024 CU 中標示為 **Add Content from External Tool**）。
3. 選擇 **FastComments**，選擇留言風格，然後點擊 **Add**。編輯器會插入一個參照深層連結資源的預留位置區塊。
4. 提交該項目。

每個深層連結嵌入都會產生自己的 FastComments 留言串，因此包含兩個嵌入式 FastComments 區塊的 Item 會有兩個獨立的留言流。

#### 可見性、發布條件與群組限制

FastComments 內容項目在其上層疊加的存取控制規則方面，與其他任何 Blackboard 內容項目的行為相同。

- Ultra：點擊該列上的可見性選擇器（**Visible to students**、**Hidden from students**、**Conditional availability**）。條件式可用性支援日期/時間範圍、針對成績冊項目的成績規則，以及針對課程群組的成員規則。
- Original：開啟項目的內容選單並選擇 **Adaptive Release** 或 **Adaptive Release: Advanced**，以按日期、成員資格、成績或檢閱狀態來限制該工具。使用項目上的 **Set Group Availability** 來限制特定課程群組。

FastComments 會遵循 Blackboard 閘門的任何決定。如果 Blackboard 對某位學生隱藏該項目，該學生的 LTI 啟動就不會發生，他們也不會出現在審核檢視中。

#### 成績冊行為

FastComments 不會透過 LTI Advantage Assignment and Grade Services 回報成績。系統不會為 FastComments 內容項目自動建立成績欄位。

如果您的 Blackboard 租戶設定為為每個新內容項目自動建立成績冊欄位（無論評分中繼資料為何），仍然會出現一個空白欄位。若要隱藏它：

- Ultra：開啟 **Gradebook**，點擊欄位標題，選擇 **Edit**，然後關閉 **Show to students** 與 **Include in calculations**。或者，如果貴機構允許刪除未評分項目的欄位，也可以使用 **Delete**。
- Original：開啟 **Grade Center**，點擊欄位的箭頭，選擇 **Hide from Users (on/off)**，並可選擇在 **Column Organization** 下選擇 **Hide from Instructor View**。

#### 學生看到的內容

當學生開啟 FastComments 項目或捲動到嵌入式區塊時：

1. Blackboard 會向 FastComments 發出 LTI 1.3 訊息。學生透過 SSO 使用其 Blackboard 身分（姓名、電子郵件、頭像、角色）登入，而不會看到登入表單。
2. 留言串會在 iframe 中呈現。根據在 FastComments 中設定的留言小工具設定，討論串、回覆、提及與反應皆可使用。
3. 他們的留言會歸屬於其 Blackboard 帳號。如果學生稍後在 Blackboard 中編輯其姓名或照片，下次啟動時會更新 FastComments 個人資料。

從 Blackboard 到 FastComments 的角色對應：

- **System Administrator** 與 **Course Builder** 對應到 FastComments 的 **admin**。
- **Instructor** 與 **Teaching Assistant** 對應到 FastComments 的 **moderator**。
- **Student**、**Guest** 與 **Observer** 對應到 FastComments 的 **commenter**。

審核員會在留言串中的每則留言上直接看到審核控制項（釘選、隱藏、封禁、刪除）。

#### 鎖定公開存取（建議）

預設情況下，FastComments 的留言資料是公開可讀取的。任何能猜出留言串 URL 或 API 端點的人都可以檢視其留言，即使在 Blackboard 之外也是如此。對於課程討論，您幾乎肯定會希望將檢視權限限制為僅限已註冊的學生。

開啟您的 <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">widget customization page</a> 並建立一條啟用 **Require SSO To View Comments** 的規則，然後將安全層級設定為 **Secure SSO**，這樣留言串就只能透過已簽署的 LTI 啟動載入。

完整操作說明請參閱 [Protecting Comment Threads With Single-Sign-On](/guide-customizations-and-configuration.html#sso-require-to-view-comments)，包括如何將規則範圍限制在單一網域或頁面。

#### 留言串範圍

FastComments 以 **(Blackboard host, course ID, resource link ID)** 為每個留言串設定範圍。同一課程中的兩個 FastComments 項目會產生兩個留言串。同一個項目複製到兩個課程外殼（例如透過課程複製）會產生兩個留言串，因為 Blackboard 在複製期間會發出新的 resource link ID。若要在課程複製之間保留共用的留言串，請在啟動複製之前，使用在 FastComments 中設定的明確 thread URN 進行 Deep Linking。

#### Blackboard 特有的疑難排解

**FastComments 圖塊未出現在 Build Content 選單（Original）或 Content Market（Ultra）中。** 管理員已核准該工具，但機構政策仍封鎖相關放置點。前往 **Administrator Panel** > **Integrations** > **LTI Tool Providers**，編輯 FastComments 項目，並確認 **Course Content Tool**（Original）與 **Course Content Tool - allow students** / **Deep Linking content tool**（Ultra）兩個放置點皆已啟用。儲存並重新整理課程頁面。

**啟動時出現「Tool not configured for this context」或「Tool is not deployed」錯誤。** 動態註冊期間註冊的部署範圍與課程所屬的機構內容不符。在 Blackboard 的工具提供者項目中，確認 **Deployment ID** 與 FastComments 在其 LTI 1.3 Configuration 頁面上針對此租戶顯示的內容相符。如果兩者不同，請刪除該放置點，並從全新的註冊 URL 重新執行動態註冊（<a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">在此取得</a>）。

**iframe 高度看起來固定或內容被截斷。** 某些 Blackboard 租戶隨附嚴格的內容安全政策（CSP），會封鎖預設的 LTI iframe-resize postMessage。FastComments 會同時發出 Canvas 風格的 `lti.frameResize` 訊息與 IMS 規範格式的 `org.imsglobal.lti.frameResize` 訊息以最大化相容性，但租戶層級的 CSP 覆寫會封鎖父視窗的監聽器。請您的管理員確認 `*.fastcomments.com` 已列入 LTI 工具允許清單，且沒有自訂 CSP 標頭過濾 postMessage 事件。之後調整大小功能無需進一步設定即可運作。

**課程複製會重複留言串。** Blackboard 課程複製會為 LTI 放置點發出新的 resource link ID，因此複製的課程會以空的留言串開始。這是預期行為。如果您需要複製的課程繼承原始留言串，請在複製前設定使用明確 thread URN 的 Deep Linking，或聯絡 FastComments 支援以批次重新對應留言串 ID。

**學生在啟動時看到通用的 Blackboard 錯誤。** 原因是缺少或過期的 `email` claim。確認 FastComments 的機構政策在 **User Fields to Send** 下已啟用 **Role**、**Name** 與 **Email Address**。儲存後，在全新的瀏覽器工作階段中再次啟動。