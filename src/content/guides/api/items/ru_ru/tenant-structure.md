Объект `Tenant` определяет клиента FastComments.com. Его можно создать через API тенантами с доступом к white labeling. White labeled тенанты не могут создавать других white labeled тенантов (допускается только один уровень вложенности).

Структура объекта `Tenant` выглядит следующим образом:

[inline-code-attrs-start title = 'Структура Tenant'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
export enum SiteType {
    Unknown = 0,
    WordPress = 1
}

/** Это также можно настроить через API DomainConfig. **/
export interface TenantDomainConfig {
    domain: string
    emailFromName?: string
    emailFromEmail?: string
    createdAt?: string,
    siteType?: FastCommentsSiteType, // вам, скорее всего, нужен Unknown
    logoSrc?: string, // исходный путь к изображению
    logoSrc100px?: string, // уменьшенная версия для миниатюр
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
    /** https URL одного скрипта. Строка запроса не сохраняется и игнорируется при загрузке. **/
    uri: string
}

export interface TenantAllowedExtensionDomain {
    /** Например, static.example.com. Включает поддомены. **/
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
    signUpDate: number; // число по "устаревшим" причинам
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
    /** @readonly - Вычисляется на основе packageId. **/
    hasFlexPricing?: boolean
    /** @readonly **/
    flexLastBilledAmount?: number
    /** @readonly - Вычисляется на основе packageId. **/
    hasAuditing?: boolean
    /** Вы можете сохранить пару ключ-значение вместе с тенантом и использовать её для запросов. Ключи не могут содержать "." или "$" и не могут быть длиннее 100 символов. Значения не могут быть длиннее 2 тыс. символов. **/
    meta?: Record<string, string | null>
    /** Скрипты, которые виджет комментариев может загружать как расширения, в дополнение к скриптам с доменов в domainConfiguration. Максимум 100. **/
    allowedExtensionScripts?: TenantAllowedExtensionScript[]
    /** Домены, с которых виджет комментариев может загружать расширения, в дополнение к доменам в domainConfiguration. Не тарифицируются как домены. Максимум 100. **/
    allowedExtensionDomains?: TenantAllowedExtensionDomain[]
}
[inline-code-end]