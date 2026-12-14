[api-resource-header-start name = 'Page'; route = 'GET /api/v1/pages/by-url-id'; creditsCost = 1; api-resource-header-end]

Tek tek sayfalar, karşılık gelen `urlId` değerleriyle getirilebilir. Bu, sayfa başlıklarını veya yorum sayılarını aramak için faydalı olabilir.

Birçok sayfa için yorum sayılarını tek seferde almak için, tek bir çağrıda 2.000 adede kadar `urlId` değeri kabul eden [toplu yorum sayısı uç noktasını](/guide-comment-count-widgets.html#comment-count-apis) kullanın.

[inline-code-attrs-start title = 'URL ID ile Sayfa cURL Örneği'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/pages/by-url-id?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=example-id-or-url'
[inline-code-end]

[inline-code-attrs-start title = 'URL ID ile Sayfa İstek Yapısı'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesRequestQueryParams {
    tenantId: string
    API_KEY: string
    urlId: string
}
[inline-code-end]

[inline-code-attrs-start title = 'URL ID ile Sayfa Yanıt Yapısı'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id'
    /** Included on failure. **/
    reason?: string
    page?: Page[] | null
}
[inline-code-end]

#### Faydalı İpucu

`urlId` gibi değerleri URI Encode yapmayı unutmayın.