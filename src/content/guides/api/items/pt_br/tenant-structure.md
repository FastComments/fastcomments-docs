O `Tenant` define um cliente da FastComments.com. Eles podem ser criados via API por tenants com acesso a white labeling. Tenants white labeled
não podem criar outros tenants white labeled (apenas um nível de aninhamento é permitido).

A estrutura do objeto `Tenant` é a seguinte:

[inline-code-attrs-start title = 'Estrutura do Tenant'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
export enum SiteType {
    Unknown = 0,
    WordPress = 1
}

/** Isso também pode ser tratado via a API DomainConfig. **/
export interface TenantDomainConfig {
    domain: string
    emailFromName?: string
    emailFromEmail?: string
    createdAt?: string,
    siteType?: FastCommentsSiteType, // você provavelmente quer Unknown
    logoSrc?: string, // caminho bruto da imagem
    logoSrc100px?: string, // redimensionado para miniaturas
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
    /** A URL https de um script. A query string não é armazenada e é ignorada ao carregar. **/
    uri: string
}

export interface TenantAllowedExtensionDomain {
    /** Por exemplo, static.example.com. Inclui subdomínios. **/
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
    signUpDate: number; // number por razões "legadas"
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
    /** @readonly - É calculado com base no packageId. **/
    hasFlexPricing?: boolean
    /** @readonly **/
    flexLastBilledAmount?: number
    /** @readonly - É calculado com base no packageId. **/
    hasAuditing?: boolean
    /** Você pode armazenar um par chave-valor com o tenant que pode usar para consultas. Chaves não podem conter "." ou "$", nem ter mais de 100 caracteres. Valores não podem ter mais de 2k caracteres. **/
    meta?: Record<string, string | null>
    /** Scripts que o widget de comentários pode carregar como extensões, além dos dos domínios em domainConfiguration. Máximo de 100. **/
    allowedExtensionScripts?: TenantAllowedExtensionScript[]
    /** Domínios dos quais o widget de comentários pode carregar extensões, além dos em domainConfiguration. Não são cobrados como domínios. Máximo de 100. **/
    allowedExtensionDomains?: TenantAllowedExtensionDomain[]
}
[inline-code-end]