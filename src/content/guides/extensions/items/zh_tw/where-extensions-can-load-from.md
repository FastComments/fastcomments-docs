留言小工具只會在其腳本來自您帳號允許的位置時才載入擴充功能。否則該擴充功能會被略過，而小工具的其餘部分會正常載入。

當擴充功能的 `path` 符合以下其中一種情況時，就會載入：

- 位於為您的帳號設定的網域上，即在 <a href="https://fastcomments.com/auth/my-account/configure-domains" target="_blank">My Domains</a> 頁面上設定的網域。
- 您新增至允許腳本清單中的腳本。
- 位於您新增至允許網域清單的網域或其子網域上。
- 位於 `localhost` 上，用於開發用途。

#### 允許腳本與網域

如果您將擴充功能託管在您自己網站以外的地方，例如 CDN 上，請在 <a href="https://fastcomments.com/auth/my-account/extension-sources" target="_blank">Extension Sources</a> 頁面上新增該位置。此頁面不在儀表板選單中。您也可以在儀表板頂部的搜尋框中輸入 `extension` 來找到它。您必須是帳號管理員才能開啟此頁面。

[app-screenshot-start url='/auth/my-account/extension-sources'; selector = '.content'; alt='Extension Sources 頁面，顯示允許腳本清單與允許網域清單，每個清單都有新增欄位'; title='Extension Sources' app-screenshot-end]

有兩個清單：

- **Allowed Scripts** 允許透過完整的 `https` 位址新增單一腳本，例如 `https://cdn.jsdelivr.net/gh/my-company/my-extension@1.0.0/my-extension.min.js`。
  查詢字串會被忽略，因此您仍然可以在 `path` 中加入類似 `?v=2` 的內容以避開快取。
- **Allowed Domains** 允許某個網域及其子網域上的所有腳本，例如 `static.example.com`。

每個清單最多可有 100 筆項目。這些項目不會被計費為網域，且除非它們同時也在 My Domains 下設定，否則留言小工具無法在這些網域上使用。

變更可能需要長達一分鐘才會生效。

#### 公用 CDN

擴充功能可以讀取和修改留言小工具中的所有內容，因此只允許您信任的位置。

公用 CDN 與檔案託管服務（例如 `cdn.jsdelivr.net`、`unpkg.com` 和 `raw.githubusercontent.com`）無法新增為網域，因為任何人都可以在那裡發布腳本。請改為將您腳本的位址新增至 Allowed Scripts，如果 CDN 支援版本號，請在位址中包含版本。

#### 使用 API

這兩個清單都是 `Tenant` 物件的一部分，分別為 `allowedExtensionScripts` 和 `allowedExtensionDomains`。您可以在<a href="/guide-api.html#tenant-post">建立</a>或<a href="/guide-api.html#tenant-patch">更新</a>租戶時設定它們。

#### 我的擴充功能無法載入

請檢查：

- `path` 是否以 `https://` 開頭。
- `path` 中的網域是否已為您的帳號設定，或該腳本或其網域是否已列在 Extension Sources 頁面上。
- 小工具設定中的 `tenantId` 是否為您新增該擴充功能的帳號。
- Allowed Scripts 中的位址是否與您使用的路徑完全相同，包括大小寫字母。