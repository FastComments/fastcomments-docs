[api-resource-header-start name = 'TenantUser'; route = 'PATCH /api/v1/tenant-users/:id'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Ta ruta omogoča posodobitev posameznega `TenantUser`.

Posodobitev `TenantUser` ima naslednje omejitve:

- `signUpDate` ne sme biti v prihodnosti.
- `locale` mora biti na seznamu [podprtih jezikov](https://github.com/FastComments/fastcomments-typescript/blob/main/src/constants.ts#L1).
- `username` mora biti enkraten na vsej strani FastComments.com. Če je to težava, priporočamo uporabo SSO.
- `email` mora biti enkraten na vsej strani FastComments.com. Če je to težava, priporočamo uporabo SSO.
- `tenantId` uporabnika ni mogoče posodobiti.

`TenantUser` lahko ustvarimo na naslednji način

[inline-code-attrs-start title = 'Primer cURL zahteve za posodobitev TenantUser'; type = 'bash'; useDemoTenantUser = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/tenant-users/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
    "username": "Some Name",
	"email": "someone@someone.com"
}'
[inline-code-end]

[inline-code-attrs-start title = 'Struktura zahteve za posodobitev TenantUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUserPatchQueryParams {
    tenantId: string
    API_KEY: string
    /** Ko se spremeni e-pošta ali uporabniško ime, lahko to nastavite na true, da se posodobijo tudi uporabnikovi komentarji. To podvoji strošek kreditov. **/
    updateComments: 'true' | 'false'
}
[inline-code-end]

[inline-code-attrs-start title = 'Struktura odgovora na posodobitev TenantUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUserPatchResponse {
    status: 'success' | 'failed'
    /** Vključeno ob napaki. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'sign-up-date-in-future' | 'unsupported-locale' | 'unauthorized' | 'username-taken' | 'email-taken' | 'unauthorized' | 'no-package' | 'invalid-package' | 'tenant-user-limit-reached' | 'user-does-not-exist'
    /** Vključeno ob napaki. **/
    reason?: string
}
[inline-code-end]