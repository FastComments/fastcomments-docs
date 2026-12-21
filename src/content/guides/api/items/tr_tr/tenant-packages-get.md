[api-resource-header-start name = 'TenantPackage'; route = 'GET /api/v1/tenant-packages'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Bu API, `skip` sorgu parametresi ile sağlanan sayfalama kullanır. TenantPackage'ler `createdAt` ve `id`'ye göre sıralanmış şekilde `100`'lük sayfalar halinde döndürülür.

Maliyet, döndürülen tenant paketi sayısına bağlıdır ve döndürülen her `10` tenant paketi için `1 kredi` tutarındadır.

[inline-code-attrs-start title = 'TenantPackage cURL Örneği'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/tenant-packages?tenantId=demo&skip=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'TenantPackage İstek Yapısı'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPackagesRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Sayfalama için atlanacak tenant paketi sayısı. **/
    skip?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'TenantPackage Yanıt Yapısı'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantPackagesResponse {
    status: 'success' | 'failed'
    /** Hata durumunda dahil edilir. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Hata durumunda dahil edilir. **/
    reason?: string
    tenantPackages?: TenantPackage[]
}
[inline-code-end]