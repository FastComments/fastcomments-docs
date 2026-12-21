[api-resource-header-start name = 'Comment'; route = 'GET /api/v1/domain-configs'; creditsCost = 1; creditsVary = true; api-resource-header-end]

To API zapewnia możliwość pobrania wszystkich obiektów `DomainConfig` dla dzierżawy (tenant).

Koszt zależy od liczby zwróconych konfiguracji domen i wynosi `1 kredyt za 1000` zwróconych konfiguracji domen, z minimum `1`.

[inline-code-attrs-start title = 'Przykład cURL GET DomainConfig'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/domain-configs?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Struktura żądania GET DomainConfig'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface GetDomainConfigsRequestQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Struktura odpowiedzi GET DomainConfig'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface GetDomainConfigsResponse {
    status: 'success' | 'failed'
    /** Dołączane w przypadku błędu. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Dołączane w przypadku błędu. **/
    reason?: string
    /** Konfiguracje! **/
    configurations: DomainConfig[] | null
}
[inline-code-end]