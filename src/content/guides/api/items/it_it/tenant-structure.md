Il `Tenant` definisce un cliente di FastComments.com. Possono essere creati tramite l'API dai tenant con accesso al white labeling. I tenant white label
non possono creare altri tenant white label (è consentito solo un livello di annidamento).

La struttura dell'oggetto `Tenant` è la seguente:

[inline-code-attrs-start title = 'Struttura del Tenant'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
export enum SiteType {
    Unknown = 0,
    WordPress = 1
}

/** Questo può essere gestito anche tramite l'API DomainConfig. **/
export interface TenantDomainConfig {
    domain: string
    emailFromName?: string
    emailFromEmail?: string
    createdAt?: string,
    siteType?: FastCommentsSiteType, // probabilmente vuoi Unknown
    logoSrc?: string, // percorso raw dell'immagine
    logoSrc100px?: string, // ridimensionato per le miniature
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
    /** L'URL https di uno script. La query string non viene memorizzata e viene ignorata durante il caricamento. **/
    uri: string
}

export interface TenantAllowedExtensionDomain {
    /** Ad esempio, static.example.com. Include i sottodomini. **/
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
    signUpDate: number; // numero per ragioni "legacy"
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
    /** @readonly - Viene calcolato in base a packageId. **/
    hasFlexPricing?: boolean
    /** @readonly **/
    flexLastBilledAmount?: number
    /** @readonly - Viene calcolato in base a packageId. **/
    hasAuditing?: boolean
    /** Puoi memorizzare una coppia chiave-valore con il tenant che puoi usare per le query. Le chiavi non possono contenere "." o "$", né essere più lunghe di 100 caratteri. I valori non possono superare i 2k caratteri. **/
    meta?: Record<string, string | null>
    /** Script che il widget dei commenti può caricare come estensioni, oltre a quelli sui domini in domainConfiguration. Massimo 100. **/
    allowedExtensionScripts?: TenantAllowedExtensionScript[]
    /** Domini da cui il widget dei commenti può caricare estensioni, oltre a quelli in domainConfiguration. Non fatturati come domini. Massimo 100. **/
    allowedExtensionDomains?: TenantAllowedExtensionDomain[]
}
[inline-code-end]