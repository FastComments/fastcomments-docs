[api-resource-header-start name = 'Tenant'; route = 'GET /api/v1/tenants'; creditsCost = 1; creditsVary = true; api-resource-header-end]

To API zwraca dzierżawców (tenants) zarządzanych przez Twoją dzierżawę.

Paginacja jest zapewniana za pomocą parametru zapytania `skip`. Dzierżawy są zwracane w stronach po `100`, posortowane według `signUpDate` oraz `id`.

Koszt zależy od liczby zwróconych dzierżaw i wynosi `1 kredyt za 10` zwróconych dzierżaw.

[inline-code-attrs-start title = 'Przykład cURL dla Tenant'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/tenants?tenantId=demo&skip=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

Możesz definiować parametry `meta` na obiektach `Tenant` i wyszukiwać pasujące dzierżawy. Na przykład dla klucza `someKey` i wartości meta `some-value` możemy
zbudować obiekt JSON z tą parą klucz/wartość, a następnie zakodować go w URI jako parametr zapytania do filtrowania:

[inline-code-attrs-start title = 'Przykład cURL wyszukiwania Tenant po meta'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/tenants?tenantId=demo&skip=0&API_KEY=DEMO_API_SECRET&meta=%7B%22someKey%22%3A%22some-value%22%7D'
[inline-code-end]

[inline-code-attrs-start title = 'Struktura żądania Tenant'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantsRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Liczba dzierżaw do pominięcia w paginacji. **/
    skip?: number
    /** Filtruj po parametrach meta. **/
    meta?: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Struktura odpowiedzi Tenant'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantsResponse {
    status: 'success' | 'failed'
    /** Dołączane w przypadku błędu. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Dołączane w przypadku błędu. **/
    reason?: string
    tenants?: Tenant[]
}
[inline-code-end]