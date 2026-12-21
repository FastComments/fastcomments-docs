[api-resource-header-start name = 'TenantPackage'; route = 'GET /api/v1/tenant-packages'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Ten interfejs API korzysta ze stronicowania, udostępnianego za pomocą parametru zapytania `skip`. TenantPackages są zwracane w stronach po `100`, posortowane według `createdAt` i `id`.

Koszt zależy od liczby zwróconych pakietów dzierżawy i wynosi `1 kredyt za 10` zwróconych pakietów dzierżawy.

[inline-code-attrs-start title = 'Przykład cURL dla TenantPackage'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/tenant-packages?tenantId=demo&skip=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Struktura żądania TenantPackage'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPackagesRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Liczba pakietów dzierżawy do pominięcia w stronicowaniu. **/
    skip?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'Struktura odpowiedzi TenantPackage'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPackagesResponse {
    status: 'success' | 'failed'
    /** Dołączane w przypadku błędu. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Dołączane w przypadku błędu. **/
    reason?: string
    tenantPackages?: TenantPackage[]
}
[inline-code-end]