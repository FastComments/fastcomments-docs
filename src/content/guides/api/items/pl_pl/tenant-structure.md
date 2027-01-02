Obiekt `Tenant` definiuje klienta FastComments.com. Można go utworzyć przez API przez tenanty z dostępem do white labelingu. Tenanty z white labelingu
nie mogą tworzyć innych tenantów z white labelingu (dozwolony jest tylko jeden poziom zagnieżdżenia).

Struktura obiektu `Tenant` wygląda następująco:

[inline-code-attrs-start title = 'Struktura Tenant'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
export enum SiteType {
    Unknown = 0,
    WordPress = 1
}

/** Można to również obsłużyć przez API DomainConfig. **/
export interface TenantDomainConfig {
    domain: string
    emailFromName?: string
    emailFromEmail?: string
    createdAt?: string,
    siteType?: FastCommentsSiteType, // prawdopodobnie chcesz Unknown
    logoSrc?: string, // surowa ścieżka obrazu
    logoSrc100px?: string, // przeskalowany dla miniatur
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
    /** Adres https URL jednego skryptu. Query string nie jest przechowywany i jest ignorowany podczas ładowania. **/
    uri: string
}

export interface TenantAllowedExtensionDomain {
    /** Na przykład static.example.com. Obejmuje subdomeny. **/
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
    signUpDate: number; // liczba z powodów "dziedzictwa"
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
    /** @readonly - Obliczane na podstawie packageId. **/
    hasFlexPricing?: boolean
    /** @readonly **/
    flexLastBilledAmount?: number
    /** @readonly - Obliczane na podstawie packageId. **/
    hasAuditing?: boolean
    /** Możesz przechowywać parę klucz-wartość z tenantem, której możesz używać do zapytań. Klucze nie mogą zawierać "." ani "$" ani być dłuższe niż 100 znaków. Wartości nie mogą być dłuższe niż 2 tys. znaków. **/
    meta?: Record<string, string | null>
    /** Skrypty, które widget komentarzy może ładować jako rozszerzenia, oprócz tych z domen w domainConfiguration. Maksymalnie 100. **/
    allowedExtensionScripts?: TenantAllowedExtensionScript[]
    /** Domeny, z których widget komentarzy może ładować rozszerzenia, oprócz tych w domainConfiguration. Nie są rozliczane jako domeny. Maksymalnie 100. **/
    allowedExtensionDomains?: TenantAllowedExtensionDomain[]
}
[inline-code-end]