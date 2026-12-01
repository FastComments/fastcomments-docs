A `DomainConfig` 物件代表租戶某個網域的設定。

`DomainConfig` 物件的結構如下：

[inline-code-attrs-start title = '網域設定結構'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface DomainConfig {
    /** 一個網域，而非 URL，例如 "fastcomments.com" 或 "www.example.com"。若希望限制到子網域，可包含子網域。最長 1000 個字元。 **/
    domain: string
    /** 發送電子郵件時使用的寄件者名稱（From-Name）。 **/
    emailFromName?: string
    /** 發送電子郵件時使用的寄件者電子郵件（From-Email）。請確保已設定 SPF，允許 mail.fastcomments.com 以此屬性中使用的網域發送電子郵件。 **/
    emailFromEmail?: string
    /** 唯讀。物件建立時間。 **/
    createdAt: string
    /** 與此網域相關的標誌（logo）。用於電子郵件中。請使用 HTTPS。 **/
    logoSrc?: string
    /** 與此網域相關的較小標誌。請使用 HTTPS。 **/
    logoSrc100px?: string
    /** 用於每封已發送電子郵件頁尾的取消訂閱 URL。必須是 https，且位於你已設定的網域之一或其子網域上。支援 "[userId]" 變數。SSO 使用者會直接連結到該 URL。其他使用者會先由 FastComments 取消訂閱，然後重新導向到該 URL。請參閱下方「電子郵件自訂」。 **/
    footerUnsubscribeURL?: string
    /** 用於每封已發送電子郵件的標頭。例如可用於設定與取消訂閱相關的標頭以改善送達率。List-Unsubscribe 項目支援 "[userId]" 變數，且僅用於 SSO 使用者。 **/
    emailHeaders?: Record<string, string>
    /** 停用所有取消訂閱連結。不建議這樣做，可能會影響送達率。 **/
    disableUnsubscribeLinks?: boolean
    /** DKIM 設定。 **/
    dkim?: DomainConfigDKIM
}
[inline-code-end]

[inline-code-attrs-start title = 'DKIM 設定結構'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface DomainConfigDKIM {
    /** DKIM 記錄中的網域名稱。 **/
    domainName: string
    /** 要使用的 DKIM 金鑰選擇器（key selector）。 **/
    keySelector: string
    /** 公鑰，PEM 格式。會在 GET 回應中傳回。 **/
    publicKey: string
    /** @deprecated 不再於 API 回應中傳回。為了向下相容，寫入時仍可接受。 **/
    privateKey?: string
}
[inline-code-end]

### 用於驗證

網域設定用於決定哪些網站可以為你的帳戶託管 FastComments 小工具。這是一種基本的驗證形式，這意味著新增或移除任何網域設定都可能會影響你的 FastComments 安裝在正式環境中的可用性。

除非有意停用某個網域，否則請勿移除或更新目前正在使用之網域的 `Domain Config` 的 `domain` 屬性。

這與從 [/auth/my-account/configure-domains](https://fastcomments.com/auth/my-account/configure-domains) 移除網域的行為相同。

另請注意，從 `My Domains` UI 移除網域時，也會移除先前可能透過此 UI 為該網域新增的任何對應設定。

### 用於電子郵件自訂

電子郵件頁尾中的取消訂閱連結，以及許多電子郵件用戶端提供的一鍵取消訂閱功能，可分別透過定義 `footerUnsubscribeURL` 和 `emailHeaders` 來使用此 API 進行設定。

`footerUnsubscribeURL` 也可以不透過 API 設定，而是在 [My Domains](https://fastcomments.com/auth/my-account/configure-domains) 頁面的 **Show Advanced Options** 下，每個網域的 **Unsubscribe Page** 區段中設定。

`footerUnsubscribeURL` 必須是一個 `https://` URL，其主機是你已設定的網域之一或其子網域。例如，如果已設定 `example.com`，則 `https://example.com/unsubscribed` 和 `https://www.example.com/unsubscribed` 都是允許的。其他 URL 會被拒絕，並回傳錯誤代碼 `footer-unsubscribe-url-invalid`。

`footerUnsubscribeURL` 的行為取決於接收電子郵件的使用者：

- **SSO 使用者**會直接連結到你的 URL，其中 `[userId]` 會被替換為他們的 SSO 使用者 ID。你的網站負責將他們退出訂閱，例如透過 API 將 `SSOUser` 上的 `optedInNotifications` 設定為 `false`。
- **所有其他使用者**（例如訪客留言者）會先連結到 FastComments，因為只有 FastComments 能為他們驗證請求。FastComments 會將他們從所有留言通知電子郵件中取消訂閱，然後重新導向到你的 URL，讓你可以在自己的網站上顯示確認訊息。無需登入。如果連結已過期，FastComments 會顯示自己的錯誤頁面，而不是重新導向。

電子郵件用戶端的一鍵取消訂閱對所有使用者仍然有效。非 SSO 使用者的電子郵件一律會包含 FastComments 的 `List-Unsubscribe` 和 `List-Unsubscribe-Post` 標頭，即使 `emailHeaders` 定義了自己的標頭也一樣，因為你的端點無法驗證他們的請求。電子郵件用戶端會在背景發送一鍵請求，因此這些請求永遠不會被重新導向。

### 用於 DKIM

在定義好你的 DKIM DNS 記錄後，只需使用已定義的結構，以你的 DKIM 設定更新 DomainConfig 即可。