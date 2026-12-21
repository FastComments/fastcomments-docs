[api-resource-header-start name = 'Tenant'; route = 'GET /api/v1/tenants'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Овај API враћа тенанте којима управља ваш тенант.

Пагинација се обезбеђује преко `skip` query параметра. Тенанти се враћају у страницама од `100`, поређани по `signUpDate` и `id`.

Цена се заснива на броју враћених тенаната, и износи `1 кредит на 10` враћених тенаната.

[inline-code-attrs-start title = 'Пример cURL захтева за тенанте'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/tenants?tenantId=demo&skip=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

Можете дефинисати `meta` параметре на `Tenant` објектима и тражити одговарајуће тенанте. На пример, за кључ `someKey` и meta вредност `some-value`, можемо
конструисати JSON објекат са овим паром кључ/вредност, а затим га URI енкодирати као query параметар за филтрирање:

[inline-code-attrs-start title = 'Пример cURL упита тенаната по meta параметрима'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/tenants?tenantId=demo&skip=0&API_KEY=DEMO_API_SECRET&meta=%7B%22someKey%22%3A%22some-value%22%7D'
[inline-code-end]

[inline-code-attrs-start title = 'Структура захтева за тенанте'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantsRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Број тенаната које треба прескочити за пагинацију. **/
    skip?: number
    /** Филтрирање по meta параметрима. **/
    meta?: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура одговора за тенанте'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantsResponse {
    status: 'success' | 'failed'
    /** Укључено у случају неуспеха. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Укључено у случају неуспеха. **/
    reason?: string
    tenants?: Tenant[]
}
[inline-code-end]