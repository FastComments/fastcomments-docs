[api-resource-header-start name = 'Tenant'; route = 'PATCH /api/v1/tenants/:id'; creditsCost = 1; api-resource-header-end]

Este endpoint de API fornece a capacidade de atualizar um `Tenant` pelo `id`.

Atualizar um `Tenant` tem as seguintes restrições:

- Os seguintes valores não podem ser atualizados:
  - `hasFlexPricing` 
  - `lastBillingIssueReminderDate` 
  - `flexLastBilledAmount`
  - `managedByTenantId`
- O `signUpDate` não pode estar no futuro.
- O `name` não pode ter mais de `200 caracteres`.
- O `email` não pode ter mais de `300 caracteres`.
- O `email` deve ser único entre todos os tenants do FastComments.com.
- Ao definir `billingInfoValid` como `true`, o `billingInfo` deve ser fornecido na mesma requisição.
- Você não pode atualizar o `packageId` associado ao seu próprio tenant.
- Você não pode atualizar o `paymentFrequency` associado ao seu próprio tenant.
- `allowedExtensionScripts` e `allowedExtensionDomains` não podem ter mais de `100` entradas cada.
- Cada `uri` em `allowedExtensionScripts` deve ser a URL `https` completa de um script.
- Cada `uri` em `allowedExtensionDomains` deve ser um domínio. Curingas e CDNs públicos não são aceitos. Veja <a href="/guide-extensions.html#where-extensions-can-load-from">De Onde as Extensões Podem Carregar</a>.

`allowedExtensionScripts` e `allowedExtensionDomains` substituem a lista inteira, então inclua as entradas que deseja manter. Envie uma lista vazia para removê-las todas.

[inline-code-attrs-start title = 'Exemplo de cURL PATCH de Tenant'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/tenants/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
	"name": "Some New Name",
}'
[inline-code-end]

[inline-code-attrs-start title = 'Exemplo de cURL PATCH de Extensões Permitidas de Tenant'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/tenants/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
    "allowedExtensionScripts": [ { "uri": "https://cdn.jsdelivr.net/gh/my-company/my-extension@1.0.0/my-extension.min.js" } ],
    "allowedExtensionDomains": [ { "uri": "static.example.com" } ]
}'
[inline-code-end]

[inline-code-attrs-start title = 'Estrutura da Requisição PATCH de Tenant'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPatchQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Estrutura da Resposta PATCH de Tenant'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]

interface TenantPatchResponse {
    status: 'success' | 'failed'
    /** Incluído em caso de falha. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'unexpected-param' | 'not-found' | 'unexpected-param' | 'sign-up-date-in-future' | 'payment-frequency-invalid' | 'cannot-change-payment-frequency' | 'name-invalid' | 'email-invalid' | 'email-taken' | 'no-package' | 'invalid-package' | 'unauthorized' | 'tenant-limit-reached' | 'cannot-move-tenant' | 'cannot-change-package' | 'invalid-billing-info' | 'invalid-extension-script' | 'invalid-extension-domain' | 'too-many-extension-sources'; 
    /** Incluído em caso de falha. **/
    reason?: string
}
[inline-code-end]