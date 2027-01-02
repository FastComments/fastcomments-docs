`Tenant` definerer en FastComments.com-kunde. De kan oprettes via API'en af tenants med white labeling-adgang. White labeled tenants
kan ikke oprette andre white labeled tenants (kun ét niveau af indlejring er tilladt).

Strukturen for `Tenant`-objektet er som følger:

[inline-code-attrs-start title = 'Tenant-struktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
export enum SiteType {
    Unknown = 0,
    WordPress = 1
}

/** Dette kan også håndteres via DomainConfig API'en. **/
export interface TenantDomainConfig {
    domain: string
    emailFromName?: string
    emailFromEmail?: string
    createdAt?: string,
    siteType?: FastCommentsSiteType, // du vil sandsynligvis have Unknown
    logoSrc?: string, // rå billedsti
    logoSrc100px?: string, // ændret størrelse til thumbnails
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
    /** https-URL'en for ét script. Query-strengen gemmes ikke og ignoreres ved indlæsning. **/
    uri: string
}

export interface TenantAllowedExtensionDomain {
    /** For eksempel static.example.com. Inkluderer subdomæner. **/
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
    signUpDate: number; // tal af "legacy"-årsager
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
    /** @readonly - Beregnes baseret på packageId. **/
    hasFlexPricing?: boolean
    /** @readonly **/
    flexLastBilledAmount?: number
    /** @readonly - Beregnes baseret på packageId. **/
    hasAuditing?: boolean
    /** Du kan gemme et nøgle-værdi-par med tenanten, som du kan bruge til forespørgsler. Nøgler må ikke indeholde "." eller "$", eller være længere end 100 tegn. Værdier må ikke være længere end 2k tegn. **/
    meta?: Record<string, string | null>
    /** Scripts som comment-widget'en kan indlæse som udvidelser, ud over dem på domænerne i domainConfiguration. Maks. 100. **/
    allowedExtensionScripts?: TenantAllowedExtensionScript[]
    /** Domæner som comment-widget'en kan indlæse udvidelser fra, ud over dem i domainConfiguration. Faktureres ikke som domæner. Maks. 100. **/
    allowedExtensionDomains?: TenantAllowedExtensionDomain[]
}
[inline-code-end]