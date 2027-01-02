`Tenant` एक FastComments.com ग्राहक (customer) को परिभाषित करता है। इन्हें API के माध्यम से उन tenants द्वारा बनाया जा सकता है जिनके पास white labeling एक्सेस है। White labeled tenants
अन्य white labeled tenants नहीं बना सकते (केवल एक स्तर की nesting की अनुमति है)।

`Tenant` ऑब्जेक्ट की संरचना इस प्रकार है:

[inline-code-attrs-start title = 'Tenant संरचना'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
export enum SiteType {
    Unknown = 0,
    WordPress = 1
}

/** इसे DomainConfig API के माध्यम से भी संभाला जा सकता है। **/
export interface TenantDomainConfig {
    domain: string
    emailFromName?: string
    emailFromEmail?: string
    createdAt?: string,
    siteType?: FastCommentsSiteType, // आप शायद Unknown चाहेंगे
    logoSrc?: string, // raw image path
    logoSrc100px?: string, // thumbnails के लिए resize किया गया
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
    /** एक script का https URL। Query string संग्रहीत नहीं की जाती, और लोड करते समय अनदेखी की जाती है। **/
    uri: string
}

export interface TenantAllowedExtensionDomain {
    /** उदाहरण के लिए, static.example.com। इसमें subdomains शामिल हैं। **/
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
    signUpDate: number; // "legacy" कारणों से number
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
    /** @readonly - packageId के आधार पर गणना की जाती है। **/
    hasFlexPricing?: boolean
    /** @readonly **/
    flexLastBilledAmount?: number
    /** @readonly - packageId के आधार पर गणना की जाती है। **/
    hasAuditing?: boolean
    /** आप tenant के साथ एक key value pair संग्रहीत कर सकते हैं जिसका उपयोग आप query करने के लिए कर सकते हैं। Keys में "." या "$" नहीं हो सकता, या 100 वर्णों से अधिक लंबा नहीं हो सकता। Values 2k वर्णों से अधिक लंबी नहीं हो सकतीं। **/
    meta?: Record<string, string | null>
    /** वे scripts जिन्हें comment widget extensions के रूप में लोड कर सकता है, domainConfiguration में दिए गए domains के अलावा। अधिकतम 100। **/
    allowedExtensionScripts?: TenantAllowedExtensionScript[]
    /** वे domains जिनसे comment widget extensions लोड कर सकता है, domainConfiguration में दिए गए domains के अलावा। इन्हें domains के रूप में billed नहीं किया जाता। अधिकतम 100। **/
    allowedExtensionDomains?: TenantAllowedExtensionDomain[]
}
[inline-code-end]