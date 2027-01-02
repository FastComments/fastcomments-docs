`Tenant` definiše FastComments.com kupca. Mogu se kreirati putem API-ja od strane tenanata sa pristupom white labeling funkcionalnosti. White labeled tenanti ne mogu kreirati druge white labeled tenantе (dozvoljen je samo jedan nivo ugnježđavanja).

Struktura objekta `Tenant` je sledeća:

[inline-code-attrs-start title = 'Struktura Tenant-a'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
export enum SiteType {
    Unknown = 0,
    WordPress = 1
}

/** Ovo se takođe može obraditi putem DomainConfig API-ja. **/
export interface TenantDomainConfig {
    domain: string
    emailFromName?: string
    emailFromEmail?: string
    createdAt?: string,
    siteType?: FastCommentsSiteType, // verovatno želite Unknown
    logoSrc?: string, // putanja do sirove slike
    logoSrc100px?: string, // promenjena veličina za sličice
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
    /** https URL jednog skripta. Query string se ne čuva i ignoriše se prilikom učitavanja. **/
    uri: string
}

export interface TenantAllowedExtensionDomain {
    /** Na primer, static.example.com. Uključuje poddomene. **/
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
    signUpDate: number; // broj zbog "legacy" razloga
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
    /** @readonly - Računa se na osnovu packageId. **/
    hasFlexPricing?: boolean
    /** @readonly **/
    flexLastBilledAmount?: number
    /** @readonly - Računa se na osnovu packageId. **/
    hasAuditing?: boolean
    /** Možete sačuvati par ključ-vrednost uz tenant koji možete koristiti za upite. Ključevi ne mogu sadržati "." ili "$", niti biti duži od 100 znakova. Vrednosti ne mogu biti duže od 2k znakova. **/
    meta?: Record<string, string | null>
    /** Skripte koje comment widget može učitati kao ekstenzije, pored onih na domenima u domainConfiguration. Maksimalno 100. **/
    allowedExtensionScripts?: TenantAllowedExtensionScript[]
    /** Domeni sa kojih comment widget može učitavati ekstenzije, pored onih u domainConfiguration. Ne naplaćuju se kao domeni. Maksimalno 100. **/
    allowedExtensionDomains?: TenantAllowedExtensionDomain[]
}
[inline-code-end]