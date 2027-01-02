ה-`Tenant` מגדיר לקוח של FastComments.com. ניתן ליצור אותם באמצעות ה-API על ידי tenants עם גישה ל-white labeling. Tenants עם white labeling
אינם יכולים ליצור tenants אחרים עם white labeling (מותרת רמת קינון אחת בלבד).

המבנה של האובייקט `Tenant` הוא כדלקמן:

[inline-code-attrs-start title = 'מבנה Tenant'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
export enum SiteType {
    Unknown = 0,
    WordPress = 1
}

/** ניתן לטפל בזה גם באמצעות ה-API של DomainConfig. **/
export interface TenantDomainConfig {
    domain: string
    emailFromName?: string
    emailFromEmail?: string
    createdAt?: string,
    siteType?: FastCommentsSiteType, // כנראה שתרצה Unknown
    logoSrc?: string, // נתיב תמונה גולמי
    logoSrc100px?: string, // שונה בגודלו עבור תמונות ממוזערות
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
    /** כתובת ה-https של סקריפט אחד. מחרוזת ה-query אינה נשמרת, והיא מתעלמת בעת טעינה. **/
    uri: string
}

export interface TenantAllowedExtensionDomain {
    /** לדוגמה, static.example.com. כולל תתי-דומיינים. **/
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
    signUpDate: number; // מספר מסיבות "היסטוריות"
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
    /** @readonly - מחושב על בסיס packageId. **/
    hasFlexPricing?: boolean
    /** @readonly **/
    flexLastBilledAmount?: number
    /** @readonly - מחושב על בסיס packageId. **/
    hasAuditing?: boolean
    /** ניתן לאחסן צמד מפתח-ערך עם ה-tenant, אשר ניתן להשתמש בו לשאילתות. מפתחות אינם יכולים להכיל "." או "$", או להיות ארוכים מ-100 תווים. ערכים אינם יכולים להיות ארוכים מ-2k תווים. **/
    meta?: Record<string, string | null>
    /** סקריפטים שווידג'ט התגובות עשוי לטעון כהרחבות, בנוסף לאלו שבדומיינים ב-domainConfiguration. מקסימום 100. **/
    allowedExtensionScripts?: TenantAllowedExtensionScript[]
    /** דומיינים שמהם וידג'ט התגובות עשוי לטעון הרחבות, בנוסף לאלו שב-domainConfiguration. אינם מחויבים כדומיינים. מקסימום 100. **/
    allowedExtensionDomains?: TenantAllowedExtensionDomain[]
}
[inline-code-end]