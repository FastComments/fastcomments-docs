[api-resource-header-start name = 'Tenant'; route = 'GET /api/v1/tenants'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Bu API, sizin tenant'ınız tarafından yönetilen tenant'ları döndürür.

Sayfalama `skip` sorgu parametresi ile sağlanır. Tenant'lar `100` sayfalık gruplar halinde, `signUpDate` ve `id` sırasına göre döndürülür.

Maliyet, döndürülen tenant sayısına bağlıdır; döndürülen her `10 tenant için 1 kredi` tutarındadır.

[inline-code-attrs-start title = 'Tenant cURL Örneği'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/tenants?tenantId=demo&skip=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

`Tenant` nesneleri üzerinde `meta` parametreleri tanımlayabilir ve eşleşen tenant'ları sorgulayabilirsiniz. Örneğin, `someKey` anahtarı ve `some-value` meta değeri için, bu anahtar/değer çifti ile bir JSON nesnesi oluşturup, filtrelemek için URI olarak kodlanmış bir sorgu parametresi olarak kullanabiliriz:

[inline-code-attrs-start title = 'Meta ile Tenant Sorgulama cURL Örneği'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/tenants?tenantId=demo&skip=0&API_KEY=DEMO_API_SECRET&meta=%7B%22someKey%22%3A%22some-value%22%7D'
[inline-code-end]

[inline-code-attrs-start title = 'Tenant İstek Yapısı'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantsRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Sayfalama için atlanacak tenant sayısı. **/
    skip?: number
    /** Meta parametrelerine göre filtrele. **/
    meta?: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Tenant Yanıt Yapısı'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantsResponse {
    status: 'success' | 'failed'
    /** Başarısızlık durumunda dahil edilir. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Başarısızlık durumunda dahil edilir. **/
    reason?: string
    tenants?: Tenant[]
}
[inline-code-end]