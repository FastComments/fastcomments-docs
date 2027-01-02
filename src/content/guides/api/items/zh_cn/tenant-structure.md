`Tenant`（租户）定义了一个 FastComments.com 客户。拥有白标（white labeling）权限的租户可以通过 API 创建租户。白标租户不能创建其他白标租户（仅允许一层嵌套）。

`Tenant` 对象的结构如下：

[inline-code-attrs-start title = 'Tenant 结构'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
export enum SiteType {
    Unknown = 0,
    WordPress = 1
}

/** 这也可以通过 DomainConfig API 处理。 **/
export interface TenantDomainConfig {
    domain: string
    emailFromName?: string
    emailFromEmail?: string
    createdAt?: string,
    siteType?: FastCommentsSiteType, // 你可能想要 Unknown
    logoSrc?: string, // 原始图片路径
    logoSrc100px?: string, // 为缩略图调整大小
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
    /** 单个脚本的 https URL。查询字符串不会被存储，加载时会被忽略。 **/
    uri: string
}

export interface TenantAllowedExtensionDomain {
    /** 例如，static.example.com。包含子域名。 **/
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
    signUpDate: number; // 由于"历史遗留"原因使用数字类型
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
    /** @readonly - 基于 packageId 计算。 **/
    hasFlexPricing?: boolean
    /** @readonly **/
    flexLastBilledAmount?: number
    /** @readonly - 基于 packageId 计算。 **/
    hasAuditing?: boolean
    /** 你可以在租户上存储一个键值对，用于查询。键不能包含 "." 或 "$"，且长度不能超过 100 个字符。值的长度不能超过 2k 个字符。 **/
    meta?: Record<string, string | null>
    /** 评论组件可以作为扩展加载的脚本，此外还包括 domainConfiguration 中域名上的脚本。最多 100 个。 **/
    allowedExtensionScripts?: TenantAllowedExtensionScript[]
    /** 评论组件可以从中加载扩展的域名，此外还包括 domainConfiguration 中的域名。不计入域名计费。最多 100 个。 **/
    allowedExtensionDomains?: TenantAllowedExtensionDomain[]
}
[inline-code-end]