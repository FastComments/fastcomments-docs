`Tenant`, bir FastComments.com müşterisini tanımlar. Beyaz etiket (white labeling) erişimi olan kiracılar (tenant) tarafından API aracılığıyla oluşturulabilir. Beyaz etiketli kiracılar başka beyaz etiketli kiracılar oluşturamaz (yalnızca tek seviyeli iç içe geçmeye izin verilir).

`Tenant` nesnesinin yapısı aşağıdaki gibidir:

[inline-code-attrs-start title = 'Tenant Yapısı'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
export enum SiteType {
    Unknown = 0,
    WordPress = 1
}

/** Bu, DomainConfig API aracılığıyla da yönetilebilir. **/
export interface TenantDomainConfig {
    domain: string
    emailFromName?: string
    emailFromEmail?: string
    createdAt?: string,
    siteType?: FastCommentsSiteType, // muhtemelen Unknown istersiniz
    logoSrc?: string, // ham görsel yolu
    logoSrc100px?: string, // küçük resimler için yeniden boyutlandırılmış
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
    /** Tek bir betiğin https URL'si. Sorgu dizesi saklanmaz ve yüklenirken yok sayılır. **/
    uri: string
}

export interface TenantAllowedExtensionDomain {
    /** Örneğin, static.example.com. Alt alan adlarını içerir. **/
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
    signUpDate: number; // "eski" nedenlerden dolayı number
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
    /** @readonly - packageId temel alınarak hesaplanır. **/
    hasFlexPricing?: boolean
    /** @readonly **/
    flexLastBilledAmount?: number
    /** @readonly - packageId temel alınarak hesaplanır. **/
    hasAuditing?: boolean
    /** Kiracıyla birlikte sorgulamak için kullanabileceğiniz bir anahtar-değer çifti saklayabilirsiniz. Anahtarlar "." veya "$" içeremez ya da 100 karakterden uzun olamaz. Değerler 2 bin karakterden uzun olamaz. **/
    meta?: Record<string, string | null>
    /** Yorum bileşeninin, domainConfiguration içindeki alan adlarındakilere ek olarak uzantı olarak yükleyebileceği betikler. En fazla 100. **/
    allowedExtensionScripts?: TenantAllowedExtensionScript[]
    /** Yorum bileşeninin, domainConfiguration içindekilere ek olarak uzantı yükleyebileceği alan adları. Alan adı olarak faturalandırılmaz. En fazla 100. **/
    allowedExtensionDomains?: TenantAllowedExtensionDomain[]
}
[inline-code-end]