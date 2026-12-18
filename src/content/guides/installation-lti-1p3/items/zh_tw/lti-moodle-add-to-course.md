本指南說明在網站管理員註冊工具並設定為顯示在活動選擇器之後，如何將 FastComments 加入 Moodle 4.x 課程。如果 FastComments 尚未註冊，請先參閱 Moodle 註冊指南。

#### 以編輯模式開啟課程

1. 以該課程的編輯教師（或更高權限）身分登入 Moodle。
2. 開啟課程。
3. 使用課程標題右上角的開關，開啟 **Edit mode**（編輯模式）。

Moodle 4.x 以全螢幕活動選擇器對話框取代了 3.x 使用的舊版「Add an activity or resource」下拉選單。Moodle 4.5 保留了相同的選擇器，但在頂部新增了星號/收藏列，因此只要釘選一次 FastComments，之後就能更快找到它。

#### 新增 FastComments 活動

1. 捲動到討論所屬的課程區段（主題或週）。
2. 點擊該區段底部的 **Add an activity or resource**。
3. 在選擇器對話框中，選擇 **FastComments**。如果沒有看到，請跳至下方的疑難排解區段。

活動設定表單會開啟。重要的欄位：

- **Activity name**（必填）。顯示在課程頁面和成績冊中。範例：`Week 3 Discussion`。
- **Activity description**。選填的簡介文字，會顯示在留言串上方。
- **Show description on course page**。若希望不用點進活動就能看到描述，請勾選此項。
- **Preconfigured tool**。設為 `FastComments`（從選擇器啟動時會自動選取）。請勿更改。
- **Launch container**。設為 **New window**。為什麼「Same window」在某些 Moodle 部署環境中會出問題，請參閱疑難排解區段。
- **Tool URL**、**Public key**、**Shared secret**、**Custom parameters**。留空。動態註冊已在網站層級處理這些設定。

捲動到底部並點擊 **Save and return to course**（或 **Save and display** 以立即開啟活動）。

活動會以帶有 FastComments 圖示的一列出現在區段中。學生點擊該列即可開啟留言串。

#### 使用編輯器內嵌 FastComments

若要在頁面（Page）、書籍章節（Book）、課程（Lesson）或任何其他使用 Atto 或 TinyMCE 編輯器的資源中嵌入留言串：

1. 以編輯模式開啟資源。
2. 將游標放在留言串應出現的位置。
3. 在編輯器工具列中，點擊 **LTI** / **External tool** 按鈕。在 Atto 中標示為「Insert LTI Advantage content」。在 TinyMCE（Moodle 4.3+ 的預設編輯器）中，它位於 **More** 選單下的 **External tools**。
4. 從工具清單中選擇 **FastComments**。
5. FastComments 會詢問留言風格。留言串請保留 **Comments**，或選擇 **Collab Chat**（或 **Collab Chat + Comments**）並貼上一段閱讀材料，讓學生可以劃記並進行行內討論。點擊 **Add**。請參閱[留言風格](#lti-commenting-styles)。
6. 編輯器會插入一個 LTI 佔位區塊。儲存資源。

每個嵌入實例都是一個以深層連結內容項目 ID 為鍵值的獨立留言串，因此一個包含三個 FastComments 嵌入的頁面會有三個獨立的留言串。

#### 存取限制與群組設定

標準的 Moodle 活動設定適用於 FastComments 活動：

- **Common module settings** > **Group mode**。將此設為 **Separate groups** 或 **Visible groups** 本身並不會將 FastComments 拆分為各群組的留言串。Moodle 的群組模式只會過濾成績冊和成員清單。若要為每個群組執行獨立的留言串，請為每個群組新增一個 FastComments 活動，並使用 **Restrict access** 來限定範圍。
- **Restrict access** > **Add restriction**。支援標準的 Moodle 條件：**Date**、**Grade**、**Group**、**Grouping**、**User profile** 以及巢狀限制集。使用 **Group** 將 FastComments 活動鎖定到單一群組。
- **Activity completion**。若要追蹤完成狀態，請設為 **Students must view this activity to complete it**。除了啟動之外，FastComments 目前不會向 Moodle 回報完成事件。

#### 角色對應

FastComments 會讀取 Moodle 在每次啟動時傳送的 LTI `roles` claim，並依以下方式對應：

- Moodle **Manager** 或 **Site administrator** -> FastComments **admin**
- Moodle **Editing teacher** 或 **Non-editing teacher** -> FastComments **moderator**
- Moodle **Student** -> FastComments **commenter**
- Moodle **Guest** -> 唯讀

管理員可以刪除任何留言、封鎖使用者，以及編輯留言串設定。版主可以刪除並核准其啟動進入的留言串內的留言。自訂 Moodle 角色會繼承其來源原型（archetype）的對應。

#### 學生看到的內容

學生點擊 FastComments 活動（或捲動到頁面或書籍中的嵌入區塊）。Moodle 會透過 LTI 啟動將他們的身分傳送給 FastComments：

- 沒有登入畫面。FastComments 使用 Moodle 帳號為他們登入。
- 他們的顯示名稱、電子郵件和頭像來自 Moodle。
- 留言串的範圍限定於 `(Moodle site, course, resource link ID)`，因此複製到另一門課程的相同活動會得到全新的留言串。
- 巢狀回覆、投票和通知的運作方式與獨立的 FastComments 留言串相同。

#### 鎖定公開存取（建議）

預設情況下，FastComments 的留言資料是公開可讀取的。任何能猜到留言串 URL 或 API 端點的人都可以檢視其留言，即使是在 Moodle 之外。對於課程討論，您幾乎肯定會希望將檢視權限限制為僅限已註冊的學生。

開啟您的 <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">widget 自訂頁面</a>，建立一條啟用 **Require SSO To View Comments** 的規則，然後將安全層級設為 **Secure SSO**，這樣留言串就只能透過已簽署的 LTI 啟動載入。

完整的操作說明（包括如何將規則範圍限定到單一網域或頁面）請參閱[使用單一登入保護留言串](/guide-customizations-and-configuration.html#sso-require-to-view-comments)。

#### Moodle 疑難排解

**活動選擇器中找不到 FastComments。** 網站管理員已註冊工具，但沒有將 **Tool configuration usage** 設為 **Show in activity chooser and as a preconfigured tool**。請在 **Site administration** > **Plugins** > **Activity modules** > **External tool** > **Manage tools** > FastComments 圖塊上的齒輪圖示下修正此問題。

**設為「Same window」時啟動失敗或顯示空白框架。** Moodle 的工作階段 cookie 預設使用 `SameSite=Lax`，而某些瀏覽器會在 LTI 1.3 用於從 FastComments 返回的跨站 POST 中移除這些 cookie。請將活動的 **Launch container** 設為 **New window**。對於嵌入在頁面或書籍中的 FastComments，這是硬性要求，因為編輯器嵌入的啟動路徑總是會彈出新視窗。

**`iss` claim 是 Moodle 網站 URL，而不是租戶 ID。** FastComments 使用 Moodle 網站 URL（`wwwroot` 設定值）作為 LTI issuer。如果您的 Moodle 執行個體遷移到新網域，或您更改了 `wwwroot`，現有的 FastComments 留言串仍會綁定到舊的 issuer，且不會符合新的啟動。請針對新 URL 重新註冊工具，並視需要透過 FastComments 管理後台遷移留言串。

**活動備份與還原。** 備份課程並將其還原到新課程會建立新的資源連結 ID，因此還原的 FastComments 活動會以空的留言串開始。原始課程保留原始留言串。這是預期行為，不是錯誤。

**Moodle 4.5 TinyMCE 預設。** Moodle 4.5 在全新安裝時預設使用 TinyMCE 作為編輯器。External tool 按鈕位於 **More**（`...`）選單下，而不是主工具列。從 4.1 升級的舊網站會保留 Atto，除非管理員更改了預設值。