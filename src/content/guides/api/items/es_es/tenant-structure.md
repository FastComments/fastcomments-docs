El `Tenant` define un cliente de FastComments.com. Pueden crearse a través de la API por tenants con acceso de white labeling. Los tenants con white labeling
no pueden crear otros tenants con white labeling (solo se permite un nivel de anidamiento).

La estructura del objeto `Tenant` es la siguiente:

[inline-code-attrs-start title = 'Estructura de Tenant'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
export enum SiteType {
    Unknown = 0,
    WordPress = 1
}

/** Esto también puede gestionarse a través de la API DomainConfig. **/
export interface TenantDomainConfig {
    domain: string
    emailFromName?: string
    emailFromEmail?: string
    createdAt?: string,
    siteType?: FastCommentsSiteType, // probablemente quieras Unknown
    logoSrc?: string, // ruta de imagen sin procesar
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
    /** La URL https de un script. La cadena de consulta no se almacena y se ignora al cargar. **/
    uri: string
}

export interface TenantAllowedExtensionDomain {
    /** Por ejemplo, static.example.com. Incluye subdominios. **/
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
    signUpDate: number; // número por razones "heredadas"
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
    /** @readonly - Se calcula en función de packageId. **/
    hasFlexPricing?: boolean
    /** @readonly **/
    flexLastBilledAmount?: number
    /** @readonly - Se calcula en función de packageId. **/
    hasAuditing?: boolean
    /** Puedes almacenar un par clave-valor con el tenant que puedes usar para consultar. Las claves no pueden contener "." ni "$", ni tener más de 100 caracteres. Los valores no pueden tener más de 2k caracteres. **/
    meta?: Record<string, string | null>
    /** Scripts que el widget de comentarios puede cargar como extensiones, además de los de los dominios en domainConfiguration. Máximo 100. **/
    allowedExtensionScripts?: TenantAllowedExtensionScript[]
    /** Dominios desde los que el widget de comentarios puede cargar extensiones, además de los de domainConfiguration. No se facturan como dominios. Máximo 100. **/
    allowedExtensionDomains?: TenantAllowedExtensionDomain[]
}
[inline-code-end]