De `Tenant` definieert een FastComments.com klant. Deze kunnen via de API worden aangemaakt door tenants met white labeling toegang. White labeled tenants
kunnen geen andere white labeled tenants aanmaken (slechts één niveau van nesting is toegestaan).

De structuur van het `Tenant` object is als volgt:

[inline-code-attrs-start title = 'Tenant Structuur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
export enum SiteType {
    Unknown = 0,
    WordPress = 1
}

/** Dit kan ook worden afgehandeld via de DomainConfig API. **/
export interface TenantDomainConfig {
    domain: string
    emailFromName?: string
    emailFromEmail?: string
    createdAt?: string,
    siteType?: FastCommentsSiteType, // waarschijnlijk wil je Unknown
    logoSrc?: string, // raw afbeeldingspad
    logoSrc100px?: string, // geschaald voor thumbnails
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
    /** De https URL van één script. De query string wordt niet opgeslagen en wordt genegeerd bij het laden. **/
    uri: string
}

export interface TenantAllowedExtensionDomain {
    /** Bijvoorbeeld, static.example.com. Inclusief subdomeinen. **/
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
    signUpDate: number; // number vanwege "legacy" redenen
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
    /** @readonly - Wordt berekend op basis van packageId. **/
    hasFlexPricing?: boolean
    /** @readonly **/
    flexLastBilledAmount?: number
    /** @readonly - Wordt berekend op basis van packageId. **/
    hasAuditing?: boolean
    /** Je kunt een key-value pair opslaan bij de tenant die je kunt gebruiken om te queryen. Keys mogen geen "." of "$" bevatten, of langer zijn dan 100 tekens. Waarden mogen niet langer zijn dan 2k tekens. **/
    meta?: Record<string, string | null>
    /** Scripts die de comment widget kan laden als extensies, naast die op de domeinen in domainConfiguration. Max 100. **/
    allowedExtensionScripts?: TenantAllowedExtensionScript[]
    /** Domeinen waarvan de comment widget extensies mag laden, naast die in domainConfiguration. Worden niet gefactureerd als domeinen. Max 100. **/
    allowedExtensionDomains?: TenantAllowedExtensionDomain[]
}
[inline-code-end]