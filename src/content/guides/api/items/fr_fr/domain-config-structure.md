Un objet `DomainConfig` représente la configuration d'un domaine pour un tenant.

La structure de l'objet `DomainConfig` est la suivante :

[inline-code-attrs-start title = 'Structure de Domain Config'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = 'Structure de DKIM Config'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

### Pour l'authentification

La configuration des domaines est utilisée pour déterminer quels sites peuvent héberger le widget FastComments pour votre compte. Il s'agit d'une forme basique
d'authentification, ce qui signifie que l'ajout ou la suppression de configurations de domaines peut impacter la disponibilité de votre installation FastComments
en production.

Ne supprimez pas et ne mettez pas à jour la propriété `domain` d'une `Domain Config` pour un domaine actuellement utilisé, sauf si la désactivation de ce domaine est voulue.

Cela a le même comportement que la suppression d'un domaine depuis [/auth/my-account/configure-domains](https://fastcomments.com/auth/my-account/configure-domains).

Notez également que la suppression d'un domaine depuis l'interface `My Domains` supprimera toute configuration correspondante pour ce domaine qui aurait pu être ajoutée via cette interface.

### Pour la personnalisation des e-mails

Le lien de désabonnement dans le pied de page des e-mails, ainsi que la fonctionnalité de désabonnement en un clic proposée par de nombreux clients de messagerie, peuvent être configurés via cette API en définissant respectivement `footerUnsubscribeURL` et `emailHeaders`.

`footerUnsubscribeURL` peut également être défini sans l'API, sur la page [My Domains](https://fastcomments.com/auth/my-account/configure-domains) sous **Show Advanced Options**, dans la section **Unsubscribe Page** pour chaque domaine.

`footerUnsubscribeURL` doit être une URL `https://` dont l'hôte est l'un de vos domaines configurés, ou un sous-domaine de l'un d'entre eux. Par exemple, si `example.com` est configuré, `https://example.com/unsubscribed` et `https://www.example.com/unsubscribed` sont tous deux autorisés. Les autres URL sont rejetées avec le code d'erreur `footer-unsubscribe-url-invalid`.

Le comportement de `footerUnsubscribeURL` dépend de l'utilisateur qui reçoit l'e-mail :

- Les **utilisateurs SSO** sont redirigés directement vers votre URL, avec `[userId]` remplacé par leur identifiant utilisateur SSO. Votre site est responsable de leur désinscription, par exemple en définissant `optedInNotifications` à `false` sur le `SSOUser` via l'API.
- **Tous les autres utilisateurs**, comme les commentateurs invités, sont d'abord redirigés vers FastComments, car seul FastComments peut vérifier la requête pour eux. FastComments les désinscrit de tous les e-mails de notification de commentaires, puis les redirige vers votre URL, afin que vous puissiez afficher la confirmation sur votre propre site. Aucune connexion n'est nécessaire. Si le lien a expiré, FastComments affiche sa propre page d'erreur au lieu de rediriger.

Le désabonnement en un clic depuis les clients de messagerie continue de fonctionner pour chaque utilisateur. Les utilisateurs qui ne sont pas des utilisateurs SSO reçoivent toujours les en-têtes FastComments `List-Unsubscribe` et `List-Unsubscribe-Post`, même si `emailHeaders` en définit ses propres, car votre endpoint n'a aucun moyen de vérifier leurs requêtes. Les clients de messagerie envoient les requêtes en un clic en arrière-plan, celles-ci ne sont donc jamais redirigées.

### Pour DKIM

Après avoir défini vos enregistrements DNS DKIM, mettez simplement à jour le DomainConfig avec votre configuration DKIM en utilisant la structure définie.