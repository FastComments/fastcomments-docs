Το `Tenant` ορίζει έναν πελάτη του FastComments.com. Μπορούν να δημιουργηθούν μέσω του API από tenants με πρόσβαση white labeling. Τα white labeled tenants
δεν μπορούν να δημιουργήσουν άλλα white labeled tenants (επιτρέπεται μόνο ένα επίπεδο εμφώλευσης).

Η δομή του αντικειμένου `Tenant` είναι η εξής:

[inline-code-attrs-start title = 'Δομή του Tenant'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
export enum SiteType {
    Unknown = 0,
    WordPress = 1
}

/** Αυτό μπορεί επίσης να διαχειριστεί μέσω του DomainConfig API. **/
export interface TenantDomainConfig {
    domain: string
    emailFromName?: string
    emailFromEmail?: string
    createdAt?: string,
    siteType?: FastCommentsSiteType, // πιθανότατα θέλετε το Unknown
    logoSrc?: string, // ακατέργαστη διαδρομή εικόνας
    logoSrc100px?: string, // με αλλαγή μεγέθους για thumbnails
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
    /** Το https URL ενός script. Το query string δεν αποθηκεύεται και αγνοείται κατά τη φόρτωση. **/
    uri: string
}

export interface TenantAllowedExtensionDomain {
    /** Για παράδειγμα, static.example.com. Περιλαμβάνει subdomains. **/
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
    signUpDate: number; // number για "legacy" λόγους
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
    /** @readonly - Υπολογίζεται με βάση το packageId. **/
    hasFlexPricing?: boolean
    /** @readonly **/
    flexLastBilledAmount?: number
    /** @readonly - Υπολογίζεται με βάση το packageId. **/
    hasAuditing?: boolean
    /** Μπορείτε να αποθηκεύσετε ένα ζεύγος κλειδί-τιμή με τον tenant, το οποίο μπορείτε να χρησιμοποιήσετε για αναζήτηση. Τα κλειδιά δεν μπορούν να περιέχουν "." ή "$", ούτε να υπερβαίνουν τους 100 χαρακτήρες. Οι τιμές δεν μπορούν να υπερβαίνουν τους 2k χαρακτήρες. **/
    meta?: Record<string, string | null>
    /** Scripts που μπορεί να φορτώσει το widget των σχολίων ως extensions, επιπλέον αυτών στα domains του domainConfiguration. Μέγιστο 100. **/
    allowedExtensionScripts?: TenantAllowedExtensionScript[]
    /** Domains από τα οποία μπορεί να φορτώσει extensions το widget των σχολίων, επιπλέον αυτών στο domainConfiguration. Δεν χρεώνονται ως domains. Μέγιστο 100. **/
    allowedExtensionDomains?: TenantAllowedExtensionDomain[]
}
[inline-code-end]