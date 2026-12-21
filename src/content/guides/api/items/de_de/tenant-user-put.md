[api-resource-header-start name = 'TenantUser'; route = 'PUT /api/v1/tenant-users/:id'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Diese Route bietet die Möglichkeit, einen einzelnen `TenantUser` zu ersetzen.

Das Ersetzen eines `TenantUser` unterliegt den folgenden Einschränkungen:

- Das `signUpDate` darf nicht in der Zukunft liegen.
- Das `locale` muss in der Liste der [unterstützten Sprachen](https://github.com/FastComments/fastcomments-typescript/blob/main/src/constants.ts#L1) enthalten sein.
- Der `username` muss auf der gesamten FastComments.com einzigartig sein. Falls dies ein Problem darstellt, empfehlen wir stattdessen die Verwendung von SSO.
- Die `email` muss auf der gesamten FastComments.com einzigartig sein. Falls dies ein Problem darstellt, empfehlen wir stattdessen die Verwendung von SSO.
- Sie können die `tenantId` eines Benutzers nicht aktualisieren.

Wir können einen `TenantUser` wie folgt ersetzen:

[inline-code-attrs-start title = 'TenantUser Ersetzen cURL Beispiel'; type = 'bash'; useDemoTenantUser = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PUT \
  --url 'https://fastcomments.com/api/v1/tenant-users/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
    "username": "Some Name",
	"email": "someone@someone.com"
}'
[inline-code-end]

[inline-code-attrs-start title = 'TenantUser Ersetzen Anfragestruktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUserPutQueryParams {
    tenantId: string
    API_KEY: string
    /** Wenn E-Mail oder Benutzername geändert wird, können Sie dies auf true setzen, um auch die Kommentare des Benutzers zu aktualisieren. Dies verdoppelt die Credit-Kosten. **/
    updateComments: 'true' | 'false'
}
[inline-code-end]

[inline-code-attrs-start title = 'TenantUser Ersetzen Antwortstruktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUserPutResponse {
    status: 'success' | 'failed'
    /** Im Fehlerfall enthalten. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'sign-up-date-in-future' | 'unsupported-locale' | 'unauthorized' | 'username-taken' | 'email-taken' | 'unauthorized' | 'no-package' | 'invalid-package' | 'tenant-user-limit-reached' | 'user-does-not-exist'
    /** Im Fehlerfall enthalten. **/
    reason?: string
}
[inline-code-end]