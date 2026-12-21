[api-resource-header-start name = 'TenantUser'; route = 'PATCH /api/v1/tenant-users/:id'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Denne rute giver mulighed for at opdatere en enkelt `TenantUser`.

Opdatering af en `TenantUser` har følgende begrænsninger:

- `signUpDate` må ikke være i fremtiden.
- `locale` skal være på listen over [Understøttede lokaliteter](https://github.com/FastComments/fastcomments-typescript/blob/main/src/constants.ts#L1).
- `username` skal være unik på tværs af hele FastComments.com. Hvis dette er et problem, anbefaler vi at bruge SSO i stedet.
- `email` skal være unik på tværs af hele FastComments.com. Hvis dette er et problem, anbefaler vi at bruge SSO i stedet.
- Du kan ikke opdatere `tenantId` for en bruger.

Vi kan opdatere en `TenantUser` som følger

[inline-code-attrs-start title = 'TenantUser opdatering cURL eksempel'; type = 'bash'; useDemoTenantUser = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/tenant-users/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
    "username": "Some Name",
	"email": "someone@someone.com"
}'
[inline-code-end]

[inline-code-attrs-start title = 'TenantUser opdateringsanmodningsstruktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUserPatchQueryParams {
    tenantId: string
    API_KEY: string
    /** When email or username is changed, you can set this to true to also update the user's comments. This will double the credit cost. **/
    updateComments: 'true' | 'false'
}
[inline-code-end]

[inline-code-attrs-start title = 'TenantUser opdateringssvarsstruktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUserPatchResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'sign-up-date-in-future' | 'unsupported-locale' | 'unauthorized' | 'username-taken' | 'email-taken' | 'unauthorized' | 'no-package' | 'invalid-package' | 'tenant-user-limit-reached' | 'user-does-not-exist'
    /** Included on failure. **/
    reason?: string
}
[inline-code-end]