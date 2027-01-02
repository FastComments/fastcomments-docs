[api-resource-header-start name = 'Tenant'; route = 'POST /api/v1/tenants'; creditsCost = 1; api-resource-header-end]

Diese Route bietet die Möglichkeit, einen einzelnen `Tenant` hinzuzufügen.

Das Erstellen eines `Tenant` unterliegt den folgenden Einschränkungen:

- Ein `name` ist erforderlich.
- `domainConfiguration` ist erforderlich.
- Die folgenden Werte dürfen beim Erstellen eines `Tenant` nicht angegeben werden:
  - `hasFlexPricing` 
  - `lastBillingIssueReminderDate` 
  - `flexLastBilledAmount`
- Das `signUpDate` darf nicht in der Zukunft liegen.
- Der `name` darf nicht länger als `200 Zeichen` sein.
- Die `email` darf nicht länger als `300 Zeichen` sein.
- Die `email` muss über alle Tenants von FastComments.com hinweg eindeutig sein.
- Sie können keine Tenants erstellen, wenn der übergeordnete Tenant kein gültiges `TenantPackage` definiert hat.
  - Wenn Ihr Tenant über FastComments.com erstellt wurde, sollte dies kein Problem sein.
- Sie dürfen nicht mehr Tenants erstellen, als unter `maxWhiteLabeledTenants` in Ihrem Paket definiert sind.
- Sie müssen den Query-Parameter `tenantId` angeben, der die ID Ihres `parent tenant` mit aktiviertem White Labeling ist.
- `allowedExtensionScripts` und `allowedExtensionDomains` dürfen jeweils nicht mehr als `100` Einträge enthalten.
- Jede `uri` in `allowedExtensionScripts` muss die vollständige `https`-URL eines Skripts sein.
- Jede `uri` in `allowedExtensionDomains` muss eine Domain sein. Wildcards und öffentliche CDNs werden nicht akzeptiert. Siehe <a href="/guide-extensions.html#where-extensions-can-load-from">Where Extensions Can Load From</a>.

Wir können einen `Tenant` mit nur wenigen Parametern erstellen:

[inline-code-attrs-start title = 'Tenant Erstellen cURL Beispiel'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = 'Tenant Erstellen Anfragestruktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPostQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Tenant Erstellen Antwortstruktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPostResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'unexpected-param' | 'not-found' | 'unexpected-param' | 'sign-up-date-in-future' | 'payment-frequency-invalid' | 'cannot-change-payment-frequency' | 'name-invalid' | 'email-invalid' | 'email-taken' | 'no-package' | 'invalid-package' | 'unauthorized' | 'tenant-limit-reached' | 'cannot-move-tenant' | 'cannot-change-package' | 'invalid-billing-info' | 'invalid-extension-script' | 'invalid-extension-domain' | 'too-many-extension-sources'
    /** Included on failure. **/
    reason?: string
    tenant?: Tenant; // We return the complete created tenant on success.
}
[inline-code-end]