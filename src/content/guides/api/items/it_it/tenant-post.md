[api-resource-header-start name = 'Tenant'; route = 'POST /api/v1/tenants'; creditsCost = 1; api-resource-header-end]

Questa route consente di aggiungere un singolo `Tenant`.

La creazione di un `Tenant` presenta le seguenti restrizioni:

- È richiesto un `name`.
- `domainConfiguration` è obbligatorio.
- I seguenti valori non possono essere forniti durante la creazione di un `Tenant`:
  - `hasFlexPricing` 
  - `lastBillingIssueReminderDate` 
  - `flexLastBilledAmount`
- La `signUpDate` non può essere nel futuro.
- Il `name` non può essere più lungo di `200 caratteri`.
- L'`email` non può essere più lunga di `300 caratteri`.
- L'`email` deve essere unica tra tutti i tenant di FastComments.com.
- Non è possibile creare tenant se il tenant padre non ha un `TenantPackage` valido definito.
  - Se il tuo tenant è stato creato tramite FastComments.com, questo non dovrebbe essere un problema.
- Non è possibile creare più tenant di quelli definiti in `maxWhiteLabeledTenants` nel tuo pacchetto.
- Devi specificare il parametro di query `tenantId`, che è l'id del tuo `tenant padre` con white labeling abilitato.
- `allowedExtensionScripts` e `allowedExtensionDomains` non possono contenere più di `100` voci ciascuno.
- Ogni `uri` in `allowedExtensionScripts` deve essere l'URL `https` completo di uno script.
- Ogni `uri` in `allowedExtensionDomains` deve essere un dominio. Wildcard e CDN pubblici non sono accettati. Vedi <a href="/guide-extensions.html#where-extensions-can-load-from">Da Dove Possono Caricarsi le Estensioni</a>.

Possiamo creare un `Tenant` con solo pochi parametri:

[inline-code-attrs-start title = 'Esempio cURL di Creazione Tenant'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = 'Struttura della Richiesta di Creazione Tenant'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPostQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Struttura della Risposta di Creazione Tenant'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPostResponse {
    status: 'success' | 'failed'
    /** Incluso in caso di fallimento. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'unexpected-param' | 'not-found' | 'unexpected-param' | 'sign-up-date-in-future' | 'payment-frequency-invalid' | 'cannot-change-payment-frequency' | 'name-invalid' | 'email-invalid' | 'email-taken' | 'no-package' | 'invalid-package' | 'unauthorized' | 'tenant-limit-reached' | 'cannot-move-tenant' | 'cannot-change-package' | 'invalid-billing-info' | 'invalid-extension-script' | 'invalid-extension-domain' | 'too-many-extension-sources'
    /** Incluso in caso di fallimento. **/
    reason?: string
    tenant?: Tenant; // Restituiamo il tenant completo creato in caso di successo.
}
[inline-code-end]