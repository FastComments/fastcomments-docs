Об'єкт `Tenant` визначає клієнта FastComments.com. Його можна створити через API тенантами з доступом до white labeling. Тенанти з white labeling
не можуть створювати інших тенантів з white labeling (дозволено лише один рівень вкладеності).

Структура об'єкта `Tenant` виглядає так:

[inline-code-attrs-start title = 'Структура Tenant'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
export enum SiteType {
    Unknown = 0,
    WordPress = 1
}

/** Це також можна налаштувати через API DomainConfig. **/
export interface TenantDomainConfig {
    domain: string
    emailFromName?: string
    emailFromEmail?: string
    createdAt?: string,
    siteType?: FastCommentsSiteType, // вам, ймовірно, потрібен Unknown
    logoSrc?: string, // шлях до зображення без обробки
    logoSrc100px?: string, // зменшене для мініатюр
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
    /** https-URL одного скрипту. Рядок запиту не зберігається та ігнорується під час завантаження. **/
    uri: string
}

export interface TenantAllowedExtensionDomain {
    /** Наприклад, static.example.com. Включає піддомени. **/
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
    signUpDate: number; // число через "спадкові" причини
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
    /** @readonly - Обчислюється на основі packageId. **/
    hasFlexPricing?: boolean
    /** @readonly **/
    flexLastBilledAmount?: number
    /** @readonly - Обчислюється на основі packageId. **/
    hasAuditing?: boolean
    /** Ви можете зберігати пару ключ-значення разом із тенантом, яку можна використовувати для запитів. Ключі не можуть містити "." або "$", або бути довшими за 100 символів. Значення не можуть бути довшими за 2k символів. **/
    meta?: Record<string, string | null>
    /** Скрипти, які віджет коментарів може завантажувати як розширення, на додаток до тих, що на доменах у domainConfiguration. Максимум 100. **/
    allowedExtensionScripts?: TenantAllowedExtensionScript[]
    /** Домени, з яких віджет коментарів може завантажувати розширення, на додаток до тих, що в domainConfiguration. Не тарифікуються як домени. Максимум 100. **/
    allowedExtensionDomains?: TenantAllowedExtensionDomain[]
}
[inline-code-end]