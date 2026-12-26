有時 FastComments 必須寄送電子郵件給您的使用者，尤其是在您沒有使用 Secure SSO 的情況下。

例如，當使用者首次留言時驗證其帳號或活動。FastComments 也會在他們的留言收到回覆時發送通知。

當 FastComments 寄送電子郵件給您的使用者時，我們會使用預設的寄件者名稱與電子郵件:`FastComments Robot` 和 `noreply@fastcomments.com`。

我們也會在這些電子郵件的頁尾使用我們自己的標誌。

如果您使用 FastComments Flex、Pro 或 Unlimited 版本，這些都可以透過「My Domains 頁面」針對每個網域進行自訂：

[app-screenshot-start url='/auth/my-account/configure-domains'; selector = '.content form'; alt='可自訂寄件者名稱、寄件者電子郵件與標誌上傳欄位的每網域電子郵件設定表單'; title='自訂寄件者名稱、電子郵件與標誌' app-screenshot-end]

自訂電子郵件中顯示的標誌時，請確保您上傳的尺寸與您希望在電子郵件頁尾顯示的尺寸相同。

### 自訂 `From Domain` 時

如果您自訂了 `From Domain`,電子郵件供應商與用戶端需要知道 FastComments 已獲授權代表您寄送電子郵件。否則，設定了 `From Domain` 卻未遵循以下步驟，很可能會導致電子郵件進入垃圾郵件資料夾。

#### 1. 設定 SPF

若要允許 FastComments 以您的網域安全地寄送電子郵件，請確保您新增了一條允許我們這樣做的 SPF 記錄。

請確保有 SPF 記錄允許 `mail.fastcomments.com` 和 `sib.fastcomments.com` 以您的網域寄送郵件。

關於如何執行此操作的更多資訊，請參閱：https://mailtrap.io/blog/multiple-spf-records/

#### 2. 設定 DKIM

除了 SPF 之外，您還應該設定 DKIM。當您的 DNS 設定完成後，您可以在網域設定頁面點擊「Show Advanced」以顯示每個網域的 DKIM 設定。

您也可以[呼叫 API](/guide-api.html#domain-config-structure) 來設定 DKIM 設定。

### 取消訂閱連結

使用 SSO 時，電子郵件與通知中使用的取消訂閱功能可以[透過 DomainConfigs API](/guide-api.html#domain-config-structure) 進行自訂。

### 電子郵件連結混淆

如果您網站的網域信譽導致通知郵件落入垃圾郵件資料夾，您可以將「查看留言」按鈕改為透過 `fastcomments.com` 轉送，而不是直接連結到您的頁面。信箱供應商會根據目的地信譽對電子郵件內文中的每個連結進行評分，因此當您的網域被標記時，即使您的寄送設定再乾淨，裸連結仍會增加垃圾郵件分數。

您可以在 My Domains 頁面的「Show Advanced」下、「Email Link Obfuscation」區段中啟用此功能。此設定為每個網域獨立設定。

啟用後，提及、回覆、新留言、訂閱頁面、個人資料留言以及摘要電子郵件中的連結會被改寫為短代碼，點擊後重新導向至原始頁面。目的地與您的租戶綁定：重新導向只會轉送至主機符合您已設定網域之一的 URL,且代碼會在 30 天後自動過期。

點擊後的體驗不變。讀者仍會到達您的頁面，並自動捲動至該留言的位置。