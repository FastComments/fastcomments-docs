[api-resource-header-start name = 'Tenant'; route = 'PATCH /api/v1/tenants/:id'; creditsCost = 1; api-resource-header-end]

Ce point de terminaison API permet de mettre à jour un `Tenant` par `id`.

La mise à jour d'un `Tenant` est soumise aux restrictions suivantes :

- Les valeurs suivantes ne peuvent pas être mises à jour :
  - `hasFlexPricing` 
  - `lastBillingIssueReminderDate` 
  - `flexLastBilledAmount`
  - `managedByTenantId`
- La `signUpDate` ne peut pas être dans le futur.
- Le `name` ne peut pas dépasser `200 caractères`.
- L'`email` ne peut pas dépasser `300 caractères`.
- L'`email` doit être unique parmi tous les tenants de FastComments.com.
- Lorsque `billingInfoValid` est défini à `true`, `billingInfo` doit être fourni dans la même requête.
- Vous ne pouvez pas mettre à jour le `packageId` associé à votre propre tenant.
- Vous ne pouvez pas mettre à jour le `paymentFrequency` associé à votre propre tenant.
- `allowedExtensionScripts` et `allowedExtensionDomains` ne peuvent pas contenir plus de `100` entrées chacun.
- Chaque `uri` dans `allowedExtensionScripts` doit être l'URL `https` complète d'un script.
- Chaque `uri` dans `allowedExtensionDomains` doit être un domaine. Les wildcards et les CDN publics ne sont pas acceptés. Voir <a href="/guide-extensions.html#where-extensions-can-load-from">Où les extensions peuvent être chargées</a>.

`allowedExtensionScripts` et `allowedExtensionDomains` remplacent la liste entière, incluez donc les entrées que vous souhaitez conserver. Envoyez une liste vide pour toutes les supprimer.

[inline-code-attrs-start title = 'Exemple cURL de PATCH Tenant'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/tenants/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
	"name": "Some New Name",
}'
[inline-code-end]

[inline-code-attrs-start title = 'Exemple cURL de PATCH Tenant pour les extensions autorisées'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/tenants/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
    "allowedExtensionScripts": [ { "uri": "https://cdn.jsdelivr.net/gh/my-company/my-extension@1.0.0/my-extension.min.js" } ],
    "allowedExtensionDomains": [ { "uri": "static.example.com" } ]
}'
[inline-code-end]

[inline-code-attrs-start title = 'Structure de la requête PATCH Tenant'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPatchQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Structure de la réponse PATCH Tenant'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]

interface TenantPatchResponse {
    status: 'success' | 'failed'
    /** Inclus en cas d'échec. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'unexpected-param' | 'not-found' | 'unexpected-param' | 'sign-up-date-in-future' | 'payment-frequency-invalid' | 'cannot-change-payment-frequency' | 'name-invalid' | 'email-invalid' | 'email-taken' | 'no-package' | 'invalid-package' | 'unauthorized' | 'tenant-limit-reached' | 'cannot-move-tenant' | 'cannot-change-package' | 'invalid-billing-info' | 'invalid-extension-script' | 'invalid-extension-domain' | 'too-many-extension-sources'; 
    /** Inclus en cas d'échec. **/
    reason?: string
}
[inline-code-end]