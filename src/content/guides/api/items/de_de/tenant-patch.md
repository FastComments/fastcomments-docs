[api-resource-header-start name = 'Tenant'; route = 'PATCH /api/v1/tenants/:id'; creditsCost = 1; api-resource-header-end]

Dieser API-Endpunkt bietet die Möglichkeit, einen `Tenant` anhand der `id` zu aktualisieren.

Das Aktualisieren eines `Tenant` unterliegt den folgenden Einschränkungen:

- Die folgenden Werte dürfen nicht aktualisiert werden:
  - `hasFlexPricing` 
  - `lastBillingIssueReminderDate` 
  - `flexLastBilledAmount`
  - `managedByTenantId`
- Das `signUpDate` darf nicht in der Zukunft liegen.
- Der `name` darf nicht länger als `200 characters` sein.
- Die `email` darf nicht länger als `300 characters` sein.
- Die `email` muss über alle Tenants von FastComments.com hinweg eindeutig sein.
- Wenn `billingInfoValid` auf `true` gesetzt wird, muss `billingInfo` in derselben Anfrage angegeben werden.
- Sie dürfen das `packageId` Ihres eigenen Tenants nicht aktualisieren.
- Sie dürfen die `paymentFrequency` Ihres eigenen Tenants nicht aktualisieren.
- `allowedExtensionScripts` und `allowedExtensionDomains` dürfen jeweils nicht mehr als `100` Einträge enthalten.
- Jede `uri` in `allowedExtensionScripts` muss die vollständige `https`-URL eines Skripts sein.
- Jede `uri` in `allowedExtensionDomains` muss eine Domain sein. Wildcards und öffentliche CDNs werden nicht akzeptiert. Siehe <a href="/guide-extensions.html#where-extensions-can-load-from">Where Extensions Can Load From</a>.

`allowedExtensionScripts` und `allowedExtensionDomains` ersetzen die gesamte Liste, daher sollten Sie die Einträge einschließen, die Sie behalten möchten. Senden Sie eine leere Liste, um alle zu entfernen.

[inline-code-attrs-start title = 'Tenant PATCH cURL Beispiel'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/tenants/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
	"name": "Some New Name",
}'
[inline-code-end]

[inline-code-attrs-start title = 'Tenant PATCH Allowed Extensions cURL Beispiel'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/tenants/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
    "allowedExtensionScripts": [ { "uri": "https://cdn.jsdelivr.net/gh/my-company/my-extension@1.0.0/my-extension.min.js" } ],
    "allowedExtensionDomains": [ { "uri": "static.example.com" } ]
}'
[inline-code-end]

[inline-code-attrs-start title = 'Tenant PATCH Anfragestruktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPatchQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Tenant PATCH Antwortstruktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]

interface TenantPatchResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'unexpected-param' | 'not-found' | 'unexpected-param' | 'sign-up-date-in-future' | 'payment-frequency-invalid' | 'cannot-change-payment-frequency' | 'name-invalid' | 'email-invalid' | 'email-taken' | 'no-package' | 'invalid-package' | 'unauthorized' | 'tenant-limit-reached' | 'cannot-move-tenant' | 'cannot-change-package' | 'invalid-billing-info' | 'invalid-extension-script' | 'invalid-extension-domain' | 'too-many-extension-sources'; 
    /** Included on failure. **/
    reason?: string
}
[inline-code-end]