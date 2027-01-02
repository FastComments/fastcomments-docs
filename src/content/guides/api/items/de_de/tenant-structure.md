Der `Tenant` definiert einen FastComments.com-Kunden. Er kann über die API von Tenants mit White-Labeling-Zugriff erstellt werden. White-gelabelte Tenants können keine anderen white-gelabelten Tenants erstellen (nur eine Verschachtelungsebene ist erlaubt).

Die Struktur des `Tenant`-Objekts ist wie folgt:

[inline-code-attrs-start title = 'Tenant-Struktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
export enum SiteType {
    Unknown = 0,
    WordPress = 1
}

/** Dies kann auch über die DomainConfig API gehandhabt werden. **/
export interface TenantDomainConfig {
    domain: string
    emailFromName?: string
    emailFromEmail?: string
    createdAt?: string,
    siteType?: FastCommentsSiteType, // Sie möchten wahrscheinlich Unknown
    logoSrc?: string, // roher Bildpfad
    logoSrc100px?: string, // für Thumbnails skaliert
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
    /** Die https-URL eines Skripts. Der Query-String wird nicht gespeichert und beim Laden ignoriert. **/
    uri: string
}

export interface TenantAllowedExtensionDomain {
    /** Zum Beispiel static.example.com. Beinhaltet Subdomains. **/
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
    signUpDate: number; // aus "legacy"-Gründen eine Zahl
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
    /** @readonly - Wird basierend auf packageId berechnet. **/
    hasFlexPricing?: boolean
    /** @readonly **/
    flexLastBilledAmount?: number
    /** @readonly - Wird basierend auf packageId berechnet. **/
    hasAuditing?: boolean
    /** Sie können ein Schlüssel-Wert-Paar mit dem Tenant speichern, das Sie zum Abfragen verwenden können. Keys dürfen kein "." oder "$" enthalten und nicht länger als 100 Zeichen sein. Values dürfen nicht länger als 2k Zeichen sein. **/
    meta?: Record<string, string | null>
    /** Skripte, die das Kommentar-Widget als Erweiterungen laden darf, zusätzlich zu denen auf den Domains in domainConfiguration. Max. 100. **/
    allowedExtensionScripts?: TenantAllowedExtensionScript[]
    /** Domains, von denen das Kommentar-Widget Erweiterungen laden darf, zusätzlich zu denen in domainConfiguration. Werden nicht als Domains abgerechnet. Max. 100. **/
    allowedExtensionDomains?: TenantAllowedExtensionDomain[]
}
[inline-code-end]