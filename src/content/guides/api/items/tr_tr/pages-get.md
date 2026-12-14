[api-resource-header-start name = 'Page'; route = 'GET /api/v1/pages'; creditsCost = 10; api-resource-header-end]

Şu anda yalnızca hesabınızla ilişkili tüm sayfaları (veya `/by-url-id` üzerinden tek bir sayfayı) getirebilirsiniz. Daha ayrıntılı arama isterseniz, [bize ulaşın](https://fastcomments.com/auth/my-account/help).

Bu uç nokta, sayfalama olmadan her sayfayı tek bir yanıtta döndürür. Örneğin bir makale listesinde göstermek üzere birçok sayfa için yorum sayılarına ihtiyacınız varsa, bunun yerine [toplu yorum sayısı uç noktasını](/guide-comment-count-widgets.html#comment-count-apis) kullanın: tek bir çağrıda 2.000 adede kadar `urlId` değeri için sayıları döndürür ve API kredisi kullanmaz.

[inline-code-attrs-start title = 'Sayfalar cURL Örneği'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/pages?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Sayfalar İstek Yapısı'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesRequestQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Sayfalar Yanıt Yapısı'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Included on failure. **/
    reason?: string
    pages: Page[]
}
[inline-code-end]

#### Faydalı İpucu

`Comment` API'si bir `urlId` gerektirir. Size sunulan `urlId` değerlerinin nasıl göründüğünü görmek için önce `Pages` API'sini çağırabilirsiniz.