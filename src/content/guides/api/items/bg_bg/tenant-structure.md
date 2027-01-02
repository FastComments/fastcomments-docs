Обектът `Tenant` дефинира клиент на FastComments.com. Може да бъде създаден чрез API от tenants с достъп до white labeling. White labeled tenants
не могат да създават други white labeled tenants (разрешено е само едно ниво на влагане).

Структурата на обекта `Tenant` е следната:

[inline-code-attrs-start title = 'Структура на Tenant'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
export enum SiteType {
    Unknown = 0,
    WordPress = 1
}

/** Това може да се управлява и чрез DomainConfig API. **/
export interface TenantDomainConfig {
    domain: string
    emailFromName?: string
    emailFromEmail?: string
    createdAt?: string,
    siteType?: FastCommentsSiteType, // вероятно искате Unknown
    logoSrc?: string, // директен път до изображение
    logoSrc100px?: string, // преоразмерено за миниатюри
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
    /** https URL на един скрипт. Query stringът не се съхранява и се игнорира при зареждане. **/
    uri: string
}

export interface TenantAllowedExtensionDomain {
    /** Например static.example.com. Включва поддомейни. **/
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
    signUpDate: number; // число по "legacy" причини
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
    /** @readonly - Изчислява се на база packageId. **/
    hasFlexPricing?: boolean
    /** @readonly **/
    flexLastBilledAmount?: number
    /** @readonly - Изчислява се на база packageId. **/
    hasAuditing?: boolean
    /** Можете да съхраните ключ-стойност двойка с tenant-а, която да използвате за заявки. Ключовете не могат да съдържат "." или "$", или да са по-дълги от 100 символа. Стойностите не могат да са по-дълги от 2k символа. **/
    meta?: Record<string, string | null>
    /** Скриптове, които уиджетът за коментари може да зареди като разширения, в допълнение към тези на домейните в domainConfiguration. Максимум 100. **/
    allowedExtensionScripts?: TenantAllowedExtensionScript[]
    /** Домейни, от които уиджетът за коментари може да зарежда разширения, в допълнение към тези в domainConfiguration. Не се таксуват като домейни. Максимум 100. **/
    allowedExtensionDomains?: TenantAllowedExtensionDomain[]
}
[inline-code-end]