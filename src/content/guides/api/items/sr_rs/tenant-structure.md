`Tenant` дефинише FastComments.com купца. Могу се креирати преко API-ја од стране tenant-а са приступом white labeling-у. White labeled tenant-и не могу креирати друге white labeled tenant-е (дозвољен је само један ниво угњежђавања).

Структура `Tenant` објекта је следећа:

[inline-code-attrs-start title = 'Структура Tenant-а'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
export enum SiteType {
    Unknown = 0,
    WordPress = 1
}

/** Ово се такође може обрадити преко DomainConfig API-ја. **/
export interface TenantDomainConfig {
    domain: string
    emailFromName?: string
    emailFromEmail?: string
    createdAt?: string,
    siteType?: FastCommentsSiteType, // вероватно желите Unknown
    logoSrc?: string, // путања сирове слике
    logoSrc100px?: string, // промењена величина за сличице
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
    /** https URL једне скрипте. Query string се не чува и занемарује се при учитавању. **/
    uri: string
}

export interface TenantAllowedExtensionDomain {
    /** На пример, static.example.com. Укључује поддомене. **/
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
    signUpDate: number; // број због "legacy" разлога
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
    /** @readonly - Рачуна се на основу packageId. **/
    hasFlexPricing?: boolean
    /** @readonly **/
    flexLastBilledAmount?: number
    /** @readonly - Рачуна се на основу packageId. **/
    hasAuditing?: boolean
    /** Можете сачувати пар кључ-вредност са tenant-ом који можете користити за упите. Кључеви не смеју садржати "." или "$", нити бити дужи од 100 карактера. Вредности не смеју бити дуже од 2k карактера. **/
    meta?: Record<string, string | null>
    /** Скрипте које comment widget може учитати као екстензије, поред оних на доменима у domainConfiguration. Максимум 100. **/
    allowedExtensionScripts?: TenantAllowedExtensionScript[]
    /** Домени са којих comment widget може учитавати екстензије, поред оних у domainConfiguration. Не наплаћују се као домени. Максимум 100. **/
    allowedExtensionDomains?: TenantAllowedExtensionDomain[]
}
[inline-code-end]