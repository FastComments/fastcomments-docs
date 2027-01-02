`Tenant` は FastComments.com の顧客を定義します。ホワイトラベルアクセスを持つテナントは、API を通じて作成できます。ホワイトラベルテナントが他のホワイトラベルテナントを作成することはできません(ネストは 1 レベルのみ許可されます)。

`Tenant` オブジェクトの構造は以下の通りです:

[inline-code-attrs-start title = 'Tenant の構造'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
export enum SiteType {
    Unknown = 0,
    WordPress = 1
}

/** これは DomainConfig API からも処理できます。 **/
export interface TenantDomainConfig {
    domain: string
    emailFromName?: string
    emailFromEmail?: string
    createdAt?: string,
    siteType?: FastCommentsSiteType, // おそらく Unknown を指定してください
    logoSrc?: string, // 生の画像パス
    logoSrc100px?: string, // サムネイル用にリサイズ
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
    /** スクリプト 1 つの https URL。クエリ文字列は保存されず、読み込み時には無視されます。 **/
    uri: string
}

export interface TenantAllowedExtensionDomain {
    /** 例: static.example.com。サブドメインを含みます。 **/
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
    signUpDate: number; // 「レガシー」な理由により number 型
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
    /** @readonly - packageId に基づいて計算されます。 **/
    hasFlexPricing?: boolean
    /** @readonly **/
    flexLastBilledAmount?: number
    /** @readonly - packageId に基づいて計算されます。 **/
    hasAuditing?: boolean
    /** テナントにキーと値のペアを保存でき、クエリに使用できます。キーに "." や "$" は使用できず、100 文字を超えることはできません。値は 2k 文字を超えることはできません。 **/
    meta?: Record<string, string | null>
    /** コメントウィジェットが domainConfiguration のドメイン上のものに加えて拡張機能として読み込めるスクリプト。最大 100 件。 **/
    allowedExtensionScripts?: TenantAllowedExtensionScript[]
    /** コメントウィジェットが domainConfiguration のものに加えて拡張機能を読み込めるドメイン。ドメインとして課金されません。最大 100 件。 **/
    allowedExtensionDomains?: TenantAllowedExtensionDomain[]
}
[inline-code-end]