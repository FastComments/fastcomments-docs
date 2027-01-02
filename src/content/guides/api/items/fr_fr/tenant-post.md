[api-resource-header-start name = 'Tenant'; route = 'POST /api/v1/tenants'; creditsCost = 1; api-resource-header-end]

Cette route permet d'ajouter un seul `Tenant`.

La création d'un `Tenant` est soumise aux restrictions suivantes :

- Un `name` est requis.
- `domainConfiguration` est requis.
- Les valeurs suivantes ne peuvent pas être fournies lors de la création d'un `Tenant` :
  - `hasFlexPricing` 
  - `lastBillingIssueReminderDate` 
  - `flexLastBilledAmount`
- La `signUpDate` ne peut pas être dans le futur.
- Le `name` ne peut pas dépasser `200 caractères`.
- L'`email` ne peut pas dépasser `300 caractères`.
- L'`email` doit être unique parmi tous les tenants de FastComments.com.
- Vous ne pouvez pas créer de tenants si le tenant parent n'a pas de `TenantPackage` valide défini.
  - Si votre tenant a été créé via FastComments.com, cela ne devrait pas poser de problème.
- Vous ne pouvez pas créer plus de tenants que la valeur définie dans `maxWhiteLabeledTenants` de votre package.
- Vous devez spécifier le paramètre de requête `tenantId`, qui est l'identifiant de votre `tenant parent` avec le white labeling activé.
- `allowedExtensionScripts` et `allowedExtensionDomains` ne peuvent pas contenir plus de `100` entrées chacun.
- Chaque `uri` dans `allowedExtensionScripts` doit être l'URL `https` complète d'un script.
- Chaque `uri` dans `allowedExtensionDomains` doit être un domaine. Les wildcards et les CDN publics ne sont pas acceptés. Voir <a href="/guide-extensions.html#where-extensions-can-load-from">Where Extensions Can Load From</a>.

Nous pouvons créer un `Tenant` avec seulement quelques paramètres :

[inline-code-attrs-start title = 'Exemple cURL de création de Tenant'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request POST \
  --url 'https://fastcomments.com/api/v1/tenants?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
    "name": "Some Name",
	"email": "someone@someone.com",
    "domainConfiguration": [ { "domain": "somedomain.com" } ]
}'
[inline-code-end]

[inline-code-attrs-start title = 'Structure de la requête de création de Tenant'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPostQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Structure de la réponse de création de Tenant'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPostResponse {
    status: 'success' | 'failed'
    /** Inclut en cas d'échec. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'unexpected-param' | 'not-found' | 'unexpected-param' | 'sign-up-date-in-future' | 'payment-frequency-invalid' | 'cannot-change-payment-frequency' | 'name-invalid' | 'email-invalid' | 'email-taken' | 'no-package' | 'invalid-package' | 'unauthorized' | 'tenant-limit-reached' | 'cannot-move-tenant' | 'cannot-change-package' | 'invalid-billing-info' | 'invalid-extension-script' | 'invalid-extension-domain' | 'too-many-extension-sources'
    /** Inclut en cas d'échec. **/
    reason?: string
    tenant?: Tenant; // Nous renvoyons le tenant créé complet en cas de succès.
}
[inline-code-end]