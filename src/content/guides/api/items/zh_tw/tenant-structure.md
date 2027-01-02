`Tenant` 定義了一個 FastComments.com 客戶。具有白標（white labeling）存取權限的租戶可以透過 API 建立它們。白標租戶無法建立其他白標租戶（僅允許一層巢狀）。

`Tenant` 物件的結構如下：

[inline-code-attrs-start title = 'Tenant 結構'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
export enum SiteType {
    Unknown = 0,
    WordPress = 1
}

/** 這也可以透過 DomainConfig API 處理。 **/
export interface TenantDomainConfig {
    domain: string
    emailFromName?: string
    emailFromEmail?: string
    createdAt?: string,
    siteType?: FastCommentsSiteType, // 你可能想要 Unknown
    logoSrc?: string, // 原始圖片路徑
    logoSrc100px?: string, // 縮放以用於縮圖
    footerUnsubscribeURL?: string,
    emailHeaders?: Record<string, string>,
    disableUnsubscribeLinks?: boolean,
    dkim?: {
        domainName: string,
        keySelector: string,
        privateKey: string
    }
}

export interface TenantBillingInfo {
    name: string
    address: string
    city: string
    state: string
    zip: string
    country: string
}

export interface TenantAllowedExtensionScript {
    /** 單一腳本的 https URL。查詢字串不會被儲存，載入時會被忽略。 **/
    uri: string
}

export interface TenantAllowedExtensionDomain {
    /** 例如，static.example.com。包含子網域。 **/
    uri: string
}

export enum TenantPaymentFrequency {
    Monthly = 0,
    Annually = 1
}

export interface Tenant {
    id: string
    name: string
    email?: string
    signUpDate: number; // 由於「歷史遺留」原因為數字
    packageId?: string | null
    paymentFrequency?: TenantPaymentFrequency
    billingInfoValid?: boolean
    billingHandledExternally?: boolean
    createdBy?: string
    isSetup?: boolean
    domainConfiguration: FastCommentsAPITenantDomainConfig[]
    billingInfo?: FastCommentsAPITenantBillingInfo
    stripeCustomerId?: string
    stripeSubscriptionId?: string
    stripePlanId?: string
    enableProfanityFilter?: boolean
    enableSpamFilter?: boolean
    lastBillingIssueReminderDate?: string
    removeUnverifiedComments?: boolean
    unverifiedCommentsTTLms?: number
    commentsRequireApproval?: boolean
    autoApproveCommentOnVerification?: boolean
    sendProfaneToSpam?: boolean
    /** @readonly - 根據 packageId 計算。 **/
    hasFlexPricing?: boolean
    /** @readonly **/
    flexLastBilledAmount?: number
    /** @readonly - 根據 packageId 計算。 **/
    hasAuditing?: boolean
    /** 你可以在租戶上儲存鍵值對，並用於查詢。鍵不能包含「.」或「$」，且長度不能超過 100 個字元。值的長度不能超過 2k 個字元。 **/
    meta?: Record<string, string | null>
    /** 留言小工具除了 domainConfiguration 中網域的腳本外，可載入作為擴充功能的腳本。最多 100 個。 **/
    allowedExtensionScripts?: TenantAllowedExtensionScript[]
    /** 留言小工具除了 domainConfiguration 中的網域外，可從中載入擴充功能的網域。不會計入網域計費。最多 100 個。 **/
    allowedExtensionDomains?: TenantAllowedExtensionDomain[]
}
[inline-code-end]