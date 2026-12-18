一旦 FastComments 在平台上完成註冊，講師即可使用平台的標準外部工具流程將其加入課程內容。本頁面涵蓋 Sakai 23.x 與 Schoology Enterprise。

#### 鎖定公開存取（建議）

預設情況下，FastComments 的留言資料在兩個平台上都是公開可讀的。任何能猜出討論串 URL 或 API 端點的人都可以檢視其留言，即使是在 Sakai 或 Schoology 之外。對於課程討論，您幾乎肯定會希望將檢視權限限制為僅限已註冊的學生。

開啟您的 <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">widget customization page</a> 並建立一條啟用 **Require SSO To View Comments** 的規則，然後將安全層級設為 **Secure SSO**，這樣討論串就只能透過已簽署的 LTI 啟動載入。

完整的操作說明請參閱 [Protecting Comment Threads With Single-Sign-On](/guide-customizations-and-configuration.html#sso-require-to-view-comments)，包括如何將規則範圍限定在單一網域或頁面。

#### Sakai

**1. 將 FastComments 新增至網站**

網站維護者可依網站為單位啟用此工具：

1. 開啟網站並在左側導覽中點擊 **Site Info**。
2. 點擊 **Manage Tools**。
3. 捲動至 **External Tools** 清單並開啟 **FastComments**。
4. 點擊 **Continue**，檢視工具清單，然後點擊 **Finish**。

FastComments 現在會作為左側導覽項目出現在網站中。

**2. 重新排序左側導覽項目**

前往 **Site Info** > **Tool Order**。將 **FastComments** 拖曳至所需位置並點擊 **Save**。您也可以在此畫面重新命名導覽標籤，並對學生隱藏它。

**3. 內嵌於 Lessons 頁面**

若要將 FastComments 直接放置在 Lessons 頁面內，而非作為獨立的左側導覽工具：

1. 在網站中開啟 **Lessons** 工具。
2. 點擊 **Add Content** > **Add External Tool**。
3. 從清單中選擇 **FastComments**。
4. 如果 FastComments 在註冊時宣告了 Deep Linking，Sakai 會開啟 FastComments 留言樣式選擇器：保留 **Comments**，或選擇 **Collab Chat**（或 **Collab Chat + Comments**）並貼上一個閱讀項目，然後點擊 **Add**。如果未宣告 Deep Linking，Sakai 會插入一個帶有留言的預設啟動連結。
5. 儲存 Lessons 項目。

每個內嵌實例都有自己獨立的討論串，範圍限定於該資源連結。

**4. 學生存取的權限調整**

Sakai 透過 Realms 來控管外部工具的啟動。若要確認學生可以啟動 FastComments：

1. 以 Sakai 管理員身分登入並開啟 **Administration Workspace** > **Realms**。
2. 開啟相關的 realm（例如 `!site.template.course` 或特定網站的 realm）。
3. 確認 `access` 角色已啟用 `lti.launch`，並且 **external.tools** 群組中的角色權限已授予。
4. 儲存 realm。

若要進行網站層級的覆寫，維護者可以從 **Site Info** > **Tool Order** 依角色調整工具的可見性，對每個角色隱藏或顯示 FastComments。

**5. 學生看到的內容**

學生點擊 FastComments 左側導覽項目（或捲動至內嵌的 Lessons 區塊），即可直接進入討論串留言檢視。SSO 是自動的：Sakai 在 LTI 啟動中傳送使用者的身分，FastComments 會以其 Sakai 帳號為他們登入。

角色對應：

- Sakai `Instructor` -> FastComments 審核者
- Sakai `Admin`（Administration Workspace 中的管理員）-> FastComments 管理員
- Sakai `Student` / `access` -> FastComments 留言者

**6. Sakai 常見陷阱**

- **工具未出現在 Manage Tools 中。** 如果 FastComments 未出現在 External Tools 清單中，Sakai 管理員需要開啟工具註冊表（**Administration Workspace** > **External Tools** > **FastComments**）並將 **Stealthed** 設為 `false`。Stealthed 工具會從各網站的 Manage Tools 選擇器中隱藏。
- **在共用工作階段的瀏覽器中啟動失敗。** Sakai 的入口網站 CSRF 權杖與瀏覽器工作階段綁定。如果學生在不同分頁登入兩個 Sakai 網站，或工作階段已過期，啟動會回傳 403。解決方法：關閉其他 Sakai 分頁、登出、重新登入，然後重新啟動。如果此問題在整個叢集中發生，管理員也可以提高 `sakai.csrf.token.cache.ttl`。
- **框架內嵌。** 確認 `sakai.properties` 中的 `lti.frameheight` 足夠大（600 或更高），以免留言討論串在 Lessons 頁面內被裁切。

#### Schoology

Schoology Enterprise 有兩種安裝情境。在將工具新增至課程之前，請先確認適用哪一種。

**1. 兩種安裝情境**

- **(a) Enterprise 層級安裝。** Schoology 系統管理員已在組織層級安裝 FastComments，並將其指派給所有課程或特定課程範本。講師可略過安裝，直接進行「Add Materials」。
- **(b) 講師自行安裝。** 講師從 **Course Options** > **External Tools** > **Install LTI Apps** 將工具安裝到單一課程。自行安裝需要系統管理員先在組織層級核准 FastComments 應用程式。

**2. 將 FastComments 新增為課程教材**

在課程中：

1. 開啟課程並前往 **Materials**。
2. 點擊 **Add Materials** > **Add File/Link/External Tool**。
3. 選擇 **External Tool**。
4. 從已註冊的工具清單中選擇 **FastComments**。
5. 設定 **Name**（這是學生在教材清單中看到的名稱）以及選填的 **Description**。
6. 將 **Enable Grading**（成績回傳）保持 **OFF**。FastComments 不會將成績回報給 Schoology，因此啟用成績回傳會建立一個空白的成績簿欄位。
7. 點擊 **Submit**。

該教材現在會出現在課程教材清單中，點擊時會開啟 FastComments 討論串。

**3. 透過 Rich Text 編輯器進行內嵌**

如果系統管理員在註冊時為 FastComments 啟用了 Deep Linking 放置，講師可以將留言討論串內嵌在任何 Rich Text 欄位中（作業說明、頁面內容、討論提示）：

1. 在目標頁面開啟 Rich Text 編輯器。
2. 點擊工具列中的 **External Tool**（拼圖塊）圖示。
3. 選擇 **FastComments**。
4. 在 FastComments 留言樣式選擇器中，保留 **Comments** 或選擇 Collab Chat 樣式並貼上一個閱讀項目，然後點擊 **Add**。請參閱 [Commenting Styles](#lti-commenting-styles)。
5. 儲存頁面。

如果 External Tool 按鈕未出現在 Rich Text 編輯器中，表示此租戶上的此工具已停用 Deep Linking。請參閱下方的常見陷阱。

**4. 可見性與小組（section）指派**

Schoology 透過 Course Options 依小組（section）控管工具的可用性：

1. 從課程中，點擊 **Course Options** > **External Tools**。
2. 對於每個已安裝的 LTI 應用程式，您可以控制它是否可供課程中的所有小組使用，或僅供特定小組使用。
3. 若要將 FastComments 限制於特定小組，請取消勾選不應看到此工具的小組。
4. 小組層級的存取權也會控管哪些小組會看到 **Add Materials** > **External Tool** 中的 FastComments 項目。

**5. 學生看到的內容**

學生點擊 FastComments 教材（或捲動至內嵌內容），即可進入討論串討論。SSO 透過 Schoology LTI 啟動自動完成，並使用他們的 Schoology 帳號。

角色對應：

- Schoology `Administrator` -> FastComments 管理員
- Schoology `Instructor` -> FastComments 審核者
- Schoology `Student` -> FastComments 留言者

**6. Schoology 常見陷阱**

- **僅限 Enterprise。** 個人與免費的 Schoology 帳號無法安裝 LTI 1.3 工具。如果您的租戶是免費層級，Course Options 中將不會出現 **External Tools** 選項。請升級至 Schoology Enterprise 才能使用 FastComments。
- **Deep Linking 預設被租戶停用。** 某些 Schoology 租戶會在組織層級限制 Deep Linking 放置。在這種情況下，講師只會看到 **Add Materials** > **External Tool** 流程，而不會在 Rich Text 編輯器中看到 External Tool 按鈕。若要啟用內嵌，系統管理員需前往 **System Settings** > **Integration** > **LTI 1.3** > **FastComments** 並啟用 **Content Item / Deep Linking** 放置，然後儲存。
- **小組指派覆寫。** 如果 FastComments 是在 enterprise 層級指派的，但講師在 **Add Materials** 中看不到它，表示該課程的小組未被包含在組織層級的指派中。請系統管理員將該小組加入 FastComments 應用程式指派中。
- **教材名稱與討論串身分。** 在 Schoology 中重新命名教材不會移動留言討論串。討論串是以 LTI 資源連結 ID 為鍵值，因此重新命名會保留相同的討論串；刪除並重新建立教材則會建立一個新的空白討論串。