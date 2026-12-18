FastComments 的 LTI 1.3 整合遵循最小權限原則：僅使用啟動時所需的 claims 來識別使用者、將留言附加到正確的課程與資源，並套用基於角色的權限。

本頁其餘部分列出整合所使用的每個 claim、未請求的每項 LTI Advantage 服務，以及未收集的每類資料。安全與採購審查人員可直接從下方的表格中擷取答案。

## 從 LMS 接收的資料元素

每次 LTI 1.3 啟動都會攜帶來自 LMS 的已簽署 JWT。FastComments 僅從該 JWT 中擷取以下 claims，不使用其他任何內容：

| 欄位 | LTI claim | 用途 | 必要 | 是否儲存 |
|-------|-----------|---------|----------|--------|
| 使用者識別碼 | `sub` | 在每次啟動時一致地識別使用者，使同一人對應到同一個 FastComments SSO 使用者 | 是 | 是，作為穩定內部 SSO ID 的一部分 |
| 顯示名稱 | `name` | 顯示在使用者留言旁的署名 | 是（若缺少則回退為「LMS User」） | 是 |
| 電子郵件 | `email` | 帳號比對、通知、審核、支援聯繫 | 選填（沒有它整合仍可運作） | 有提供時儲存 |
| 頭像 URL | `picture` | 顯示在使用者的留言上 | 選填 | 僅儲存 URL；FastComments 不會下載或重新託管該圖片 |
| 角色 | `https://purl.imsglobal.org/spec/lti/claim/roles` | 判斷使用者是管理員、教師（審核者）還是學習者 | 是 | 在 SSO 工作階段上衍生出 `isAdmin` / `isModerator` 旗標 |
| 課程上下文 | `https://purl.imsglobal.org/spec/lti/claim/context` (`id`, `title`) | 將留言串與正確的 LMS 課程關聯 | 是 | 是，作為解析後頁面識別碼的一部分 |
| 資源連結 | `https://purl.imsglobal.org/spec/lti/claim/resource_link` (`id`) | 將留言與課程內正確的活動或工具放置位置關聯 | 存在時為必要 | 是，作為解析後頁面識別碼的一部分 |
| 部署 ID | `https://purl.imsglobal.org/spec/lti/claim/deployment_id` | 將啟動請求路由至正確的 FastComments 租戶設定 | 是 | 是，儲存在 FastComments LTI 設定記錄上 |

## 註冊時宣告的 Claims 與 Scopes

在 LTI 1.3 動態註冊期間，FastComments 以 `scope: ""`（無額外 OAuth scopes）註冊自身，並僅宣告以下 OpenID Connect claims：

`iss`、`sub`、`name`、`email`、`picture`

它註冊了兩種訊息類型：

- `LtiResourceLinkRequest` - 進入 FastComments 的標準課程啟動。
- `LtiDeepLinkingRequest` - 允許教師將 FastComments 工具放置於課程內。

不會向 LMS 請求任何額外的存取權杖。

## 未請求的 LTI Advantage 服務

| 服務 / scope | 是否請求 | 原因 |
|------------------|------------|--------|
| Names and Role Provisioning Services (NRPS) | 否 | 整合不需要課程名冊；使用者身分隨每次啟動一併送達 |
| Assignment and Grade Services (AGS) - lineitem、score、result scopes | 否 | 整合不感知成績冊 |
| 標準放置回傳以外的 Deep Linking | 無額外資料 | Deep linking 僅用於教師放置工具；不會列舉任何課程內容。對於 Collab Chat 樣式，FastComments 儲存的是教師貼入其自身選擇器的標題與文字，而非從 LMS 讀取的任何內容 |

## 未收集的資料

除 LTI 本身之外，FastComments 不會向 LMS 或使用者請求或接收以下內容：

| 類別 | 是否收集 |
|----------|------------|
| 學生成績 | 否 |
| 作業繳交內容 | 否 |
| 出勤記錄 | 否 |
| 完整課程名冊 | 否 |
| 政府識別碼 | 否 |
| 出生日期 | 否 |
| 郵寄地址或電話號碼 | 否 |
| 財務資訊 | 否 |
| LMS 管理員憑證 | 否 |

## 存取邊界

- FastComments 僅在由 LMS 註冊金鑰簽署的授權 LTI 1.3 啟動中接收資料。整合不會回呼 LMS 以取得額外資訊。
- 啟動權杖為單次使用且有效期限短。重放或過期的權杖會被拒絕。
- LMS 管理員控制工具在其平台內的部署位置。例如，D2L Brightspace 支援按部署的 org-unit 範圍限制與按部署的安全設定，讓管理員可將工具限制在特定課程或 org units，而非全域開放。Moodle、Blackboard、Sakai 與 Schoology 在其 LTI 1.3 實作中亦提供同等的按部署控制。

## 儲存與保留

FastComments 在有效留言服務期間內，並依據客戶設定的保留設定，保留 LTI 衍生的資料。留言資料儲存於靜態加密的正式環境儲存空間。在帳號終止或書面刪除請求時，FastComments 會依適用協議刪除或匿名化客戶資料。

完整的儲存與資料處理細節，請參閱 <a href="https://fastcomments.com/privacy-policy" target="_blank">FastComments 隱私權政策</a>。

## 審查頻率

任何需要額外 claims、scopes 或 LTI Advantage 服務的新 LTI 功能，都會在發布前進行審查，以確認所請求的存取權限是必要且與所發布的功能相稱。

## 適用於安全問卷的簡短聲明

> FastComments 對其 LTI 1.3 整合套用最小權限與資料最小化原則。該整合僅使用驗證使用者（`sub`、`name`、`email`、`picture`）、判斷其角色，以及識別留言所屬課程與資源所需的 LTI 啟動 claims。FastComments 不會請求 Names and Role Provisioning Services、Assignment and Grade Services、成績冊資料、出勤記錄、完整名冊或 LMS 管理權限。LMS 管理員保留對工具可用於哪些 org units、課程與部署的控制權。