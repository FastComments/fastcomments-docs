Le `Tenant` définit un client FastComments.com. Ils peuvent être créés via l'API par les tenants disposant d'un accès au white labeling. Les tenants en marque blanche
ne peuvent pas créer d'autres tenants en marque blanche (un seul niveau d'imbrication est autorisé).

La structure de l'objet `Tenant` est la suivante :

[inline-code-attrs-start title = 'Structure de Tenant'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
export enum SiteType {
    Unknown = 0,
    WordPress = 1
}

/** Ceci peut également être géré via l'API DomainConfig. **/
export interface TenantDomainConfig {
    domain: string
    emailFromName?: string
    emailFromEmail?: string
    createdAt?: string,
    siteType?: FastCommentsSiteType, // vous voudrez probablement Unknown
    logoSrc?: string, // chemin brut de l'image
    logoSrc100px?: string, // redimensionné pour les miniatures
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
    /** L'URL https d'un script. La chaîne de requête n'est pas stockée et est ignorée lors du chargement. **/
    uri: string
}

export interface TenantAllowedExtensionDomain {
    /** Par exemple, static.example.com. Inclut les sous-domaines. **/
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
    signUpDate: number; // number pour des raisons « legacy »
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
    /** @readonly - Est calculé à partir de packageId. **/
    hasFlexPricing?: boolean
    /** @readonly **/
    flexLastBilledAmount?: number
    /** @readonly - Est calculé à partir de packageId. **/
    hasAuditing?: boolean
    /** Vous pouvez stocker une paire clé-valeur avec le tenant, que vous pouvez utiliser pour vos requêtes. Les clés ne peuvent pas contenir « . » ou « $ », ni dépasser 100 caractères. Les valeurs ne peuvent pas dépasser 2 000 caractères. **/
    meta?: Record<string, string | null>
    /** Scripts que le widget de commentaires peut charger comme extensions, en plus de ceux des domaines dans domainConfiguration. Maximum 100. **/
    allowedExtensionScripts?: TenantAllowedExtensionScript[]
    /** Domaines depuis lesquels le widget de commentaires peut charger des extensions, en plus de ceux dans domainConfiguration. Non facturés comme domaines. Maximum 100. **/
    allowedExtensionDomains?: TenantAllowedExtensionDomain[]
}
[inline-code-end]