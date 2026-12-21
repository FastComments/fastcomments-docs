[api-resource-header-start name = 'TenantPackage'; route = 'GET /api/v1/tenant-packages'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Цей API використовує пагінацію, що надається через параметр запиту `skip`. TenantPackages повертаються сторінками по `100`, відсортованими за `createdAt` та `id`.

Вартість залежить від кількості повернутих пакетів орендаря — `1 кредит за 10` повернутих пакетів орендаря.

[inline-code-attrs-start title = 'Приклад cURL для TenantPackage'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/tenant-packages?tenantId=demo&skip=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Структура запиту TenantPackage'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPackagesRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Кількість пакетів орендаря, які потрібно пропустити для пагінації. **/
    skip?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура відповіді TenantPackage'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPackagesResponse {
    status: 'success' | 'failed'
    /** Включається у разі помилки. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Включається у разі помилки. **/
    reason?: string
    tenantPackages?: TenantPackage[]
}
[inline-code-end]