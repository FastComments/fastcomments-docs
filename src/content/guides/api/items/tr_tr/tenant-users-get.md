[api-resource-header-start name = 'TenantUser'; route = 'GET /api/v1/tenant-users'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Bu API, `skip` sorgu parametresi tarafından sağlanan sayfalandırmayı kullanır. TenantUsers, `signUpDate`, `username` ve `id`'ye göre sıralanmış şekilde `100`'lük sayfalar halinde döndürülür.

Maliyet, döndürülen tenant kullanıcı sayısına bağlıdır ve döndürülen her `10` tenant kullanıcısı için `1 kredi` tutarındadır.

[inline-code-attrs-start title = 'TenantUser cURL Örneği'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/tenant-users?tenantId=demo&page=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'TenantUser İstek Yapısı'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUsersRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Sayfalandırma için atlanacak tenant kullanıcı sayısı. **/
    skip?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'TenantUser Yanıt Yapısı'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUsersResponse {
    status: 'success' | 'failed'
    /** Başarısızlık durumunda dahil edilir. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Başarısızlık durumunda dahil edilir. **/
    reason?: string
    tenantUsers?: TenantUser[]
}
[inline-code-end]