A `DomainConfig` object represents configuration for a domain for a tenant.

The structure for the `DomainConfig` object is as follows:

[inline-code-attrs-start title = 'Domain Config Structure'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface DomainConfig {
    /** A domain, not a URL, like "fastcomments.com" or "www.example.com". Subdomain may be included if limiting to a subdomain is desired. Max 1000 characters. **/
    domain: string
    /** The From-Name used when sending emails. **/
    emailFromName?: string
    /** The From-Email used when sending emails. Ensure SPF is setup to allow mail.fastcomments.com to send emails as the domain used in this attribute. **/
    emailFromEmail?: string
    /** READONLY. When the object was created. **/
    createdAt: string
    /** The logo related to this domain. Used in emails. Use HTTPS. **/
    logoSrc?: string
    /** A smaller logo related to this domain. Use HTTPS. **/
    logoSrc100px?: string
    /** The unsubscribe URL used in the footer of every email sent. Must be https, on one of your configured domains or a subdomain of one. Supports a "[userId]" variable. SSO users are linked to it directly. Other users are unsubscribed by FastComments first, then redirected to it. See "For Email Customization" below. **/
    footerUnsubscribeURL?: string
    /** The headers used in every email sent. Useful for example for setting unsubscribe related headers to improve delivery. A List-Unsubscribe entry supports a "[userId]" variable and is only used for SSO users. **/
    emailHeaders?: Record<string, string>
    /** Disable all unsubscribe links. Not recommended, may hurt delivery rates. **/
    disableUnsubscribeLinks?: boolean
    /** DKIM Configuration. **/
    dkim?: DomainConfigDKIM
}
[inline-code-end]

[inline-code-attrs-start title = 'DKIM Config Structure'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface DomainConfigDKIM {
    /** The domain name in your DKIM record. **/
    domainName: string
    /** The DKIM key selector to use. **/
    keySelector: string
    /** The public key, in PEM format. Returned in GET responses. **/
    publicKey: string
    /** @deprecated No longer returned in API responses. Accepted on write for backwards compatibility. **/
    privateKey?: string
}
[inline-code-end]

### For Authentication

Domain Configuration is used to determine which sites can host the FastComments widget for your account. This is a basic form
of authentication, meaning adding or removing any Domain Configurations can impact the availability of your FastComments installation
in production.

Don't remove or update the `domain` property of a `Domain Config` for a domain that is currently in use unless disabling that domain is intended.

This has the same behavior as removing a domain from [/auth/my-account/configure-domains](https://fastcomments.com/auth/my-account/configure-domains).

Also note that removing a domain from the `My Domains` UI will remove any corresponding configuration for that domain that may have been added via this UI.

### For Email Customization

The unsubscribe link in the email footer, and the one-click-unsubscribe feature offered by many email clients, can be configured via this API by defining `footerUnsubscribeURL` and `emailHeaders`, respectively.

`footerUnsubscribeURL` can also be set without the API, on the [My Domains](https://fastcomments.com/auth/my-account/configure-domains) page under **Show Advanced Options**, in the **Unsubscribe Page** section for each domain.

`footerUnsubscribeURL` must be an `https://` URL whose host is one of your configured domains, or a subdomain of one. For example, if `example.com` is configured, `https://example.com/unsubscribed` and `https://www.example.com/unsubscribed` are both allowed. Other URLs are rejected with the error code `footer-unsubscribe-url-invalid`.

How `footerUnsubscribeURL` behaves depends on the user receiving the email:

- **SSO users** are linked straight to your URL, with `[userId]` replaced by their SSO user id. Your site is responsible for opting them out, for example by setting `optedInNotifications` to `false` on the `SSOUser` via the API.
- **All other users**, such as guest commenters, are linked to FastComments first, because only FastComments can verify the request for them. FastComments unsubscribes them from all comment notification emails and then redirects them to your URL, so you can show the confirmation on your own site. No sign-in is needed. If the link has expired, FastComments shows its own error page instead of redirecting.

One-click unsubscribe from email clients keeps working for every user. Users who aren't SSO users always get the FastComments `List-Unsubscribe` and `List-Unsubscribe-Post` headers, even if `emailHeaders` defines its own, since your endpoint has no way to verify their requests. Email clients send one-click requests in the background, so those are never redirected.

### For DKIM

After defining your DKIM DNS records, simply update the DomainConfig with your DKIM configuration using the defined structure. 
