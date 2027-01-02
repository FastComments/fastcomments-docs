`Tenant`는 FastComments.com 고객을 정의합니다. 화이트 라벨링 권한을 가진 테넌트가 API를 통해 생성할 수 있습니다. 화이트 라벨 테넌트는 다른 화이트 라벨 테넌트를 생성할 수 없습니다(한 단계의 중첩만 허용됩니다).

`Tenant` 객체의 구조는 다음과 같습니다:

[inline-code-attrs-start title = 'Tenant 구조'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
export enum SiteType {
    Unknown = 0,
    WordPress = 1
}

/** 이는 DomainConfig API를 통해서도 처리할 수 있습니다. **/
export interface TenantDomainConfig {
    domain: string
    emailFromName?: string
    emailFromEmail?: string
    createdAt?: string,
    siteType?: FastCommentsSiteType, // 아마도 Unknown을 원할 것입니다
    logoSrc?: string, // 원본 이미지 경로
    logoSrc100px?: string, // 썸네일용으로 리사이즈됨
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
    /** 스크립트 하나의 https URL입니다. 쿼리 문자열은 저장되지 않으며, 로드 시 무시됩니다. **/
    uri: string
}

export interface TenantAllowedExtensionDomain {
    /** 예를 들어, static.example.com입니다. 서브도메인을 포함합니다. **/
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
    signUpDate: number; // "레거시" 사유로 인한 number입니다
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
    /** @readonly - packageId를 기준으로 계산됩니다. **/
    hasFlexPricing?: boolean
    /** @readonly **/
    flexLastBilledAmount?: number
    /** @readonly - packageId를 기준으로 계산됩니다. **/
    hasAuditing?: boolean
    /** 테넌트와 함께 키-값 쌍을 저장하여 쿼리에 사용할 수 있습니다. 키는 "." 또는 "$"를 포함할 수 없으며, 100자를 초과할 수 없습니다. 값은 2k자를 초과할 수 없습니다. **/
    meta?: Record<string, string | null>
    /** domainConfiguration의 도메인에 있는 것 외에 댓글 위젯이 확장 기능으로 로드할 수 있는 스크립트입니다. 최대 100개. **/
    allowedExtensionScripts?: TenantAllowedExtensionScript[]
    /** domainConfiguration에 있는 것 외에 댓글 위젯이 확장 기능을 로드할 수 있는 도메인입니다. 도메인으로 청구되지 않습니다. 최대 100개. **/
    allowedExtensionDomains?: TenantAllowedExtensionDomain[]
}
[inline-code-end]