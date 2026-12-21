[api-resource-header-start name = 'TenantUser'; route = 'PUT /api/v1/tenant-users/:id'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Ten endpoint umożliwia zastąpienie pojedynczego `TenantUser`.

Zastąpienie `TenantUser` podlega następującym ograniczeniom:

- `signUpDate` nie może być datą z przyszłości.
- `locale` musi znajdować się na liście [obsługiwanych lokalizacji](https://github.com/FastComments/fastcomments-typescript/blob/main/src/constants.ts#L1).
- `username` musi być unikalny w całej witrynie FastComments.com. Jeśli to stanowi problem, zalecamy skorzystanie z SSO.
- `email` musi być unikalny w całej witrynie FastComments.com. Jeśli to stanowi problem, zalecamy skorzystanie z SSO.
- Nie można zaktualizować pola `tenantId` użytkownika.

Możemy utworzyć `TenantUser` w następujący sposób

[inline-code-attrs-start title = 'Przykład cURL zastąpienia TenantUser'; type = 'bash'; useDemoTenantUser = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PUT \
  --url 'https://fastcomments.com/api/v1/tenant-users/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
    "username": "Some Name",
	"email": "someone@someone.com"
}'
[inline-code-end]

[inline-code-attrs-start title = 'Struktura żądania zastąpienia TenantUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUserPutQueryParams {
    tenantId: string
    API_KEY: string
    /** When email or username is changed, you can set this to true to also update the user's comments. This will double the credit cost. **/
    updateComments: 'true' | 'false'
}
[inline-code-end]

[inline-code-attrs-start title = 'Struktura odpowiedzi zastąpienia TenantUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUserPutResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'sign-up-date-in-future' | 'unsupported-locale' | 'unauthorized' | 'username-taken' | 'email-taken' | 'unauthorized' | 'no-package' | 'invalid-package' | 'tenant-user-limit-reached' | 'user-does-not-exist'
    /** Included on failure. **/
    reason?: string
}
[inline-code-end]