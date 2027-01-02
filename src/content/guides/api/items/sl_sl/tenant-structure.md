`Tenant` definira stranko FastComments.com. Ustvarjeni so lahko prek API-ja s strani najemnikov z dostopom do white labeling. White labeled najemniki
ne morejo ustvarjati drugih white labeled najemnikov (dovoljena je samo ena raven gnezdenja).

Struktura objekta `Tenant` je naslednja:

[inline-code-attrs-start title = 'Struktura Tenant'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
export enum SiteType {
    Unknown = 0,
    WordPress = 1
}

/** To je mogoče obravnavati tudi prek API-ja DomainConfig. **/
export interface TenantDomainConfig {
    domain: string
    emailFromName?: string
    emailFromEmail?: string
    createdAt?: string,
    siteType?: FastCommentsSiteType, // verjetno želite Unknown
    logoSrc?: string, // suha pot do slike
    logoSrc100px?: string, // pomanjšano za sličice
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
    /** https URL enega skripta. Query string ni shranjen in je ob nalaganju ignoriran. **/
    uri: string
}

export interface TenantAllowedExtensionDomain {
    /** Na primer, static.example.com. Vključuje poddomene. **/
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
    signUpDate: number; // številka zaradi "legacy" razlogov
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
    /** @readonly - Izračunano na podlagi packageId. **/
    hasFlexPricing?: boolean
    /** @readonly **/
    flexLastBilledAmount?: number
    /** @readonly - Izračunano na podlagi packageId. **/
    hasAuditing?: boolean
    /** Pri najemniku lahko shranite par ključ-vrednost, ki ga lahko uporabite za poizvedbe. Ključi ne smejo vsebovati "." ali "$" in ne smejo biti daljši od 100 znakov. Vrednosti ne smejo biti daljše od 2k znakov. **/
    meta?: Record<string, string | null>
    /** Skripti, ki jih lahko komentar-vidžet naloži kot razširitve, poleg tistih na domenah v domainConfiguration. Največ 100. **/
    allowedExtensionScripts?: TenantAllowedExtensionScript[]
    /** Domene, iz katerih lahko komentar-vidžet naloži razširitve, poleg tistih v domainConfiguration. Niso obračunane kot domene. Največ 100. **/
    allowedExtensionDomains?: TenantAllowedExtensionDomain[]
}
[inline-code-end]