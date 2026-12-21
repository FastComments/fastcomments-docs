[api-resource-header-start name = 'FeedPost'; route = 'GET /api/v1/feed-posts'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Bir akıştaki gönderileri, en yeniden eskiye doğru getirir. Sayfalama imza (cursor) tabanlıdır: bir sonraki sayfayı almak için aldığınız son gönderinin `id` değerini `afterId` olarak iletin.

Dönen her on gönderi için bir kredi ücreti alınır; minimum bir kredidir.

[inline-code-attrs-start title = 'FeedPost cURL Örneği'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/feed-posts?tenantId=demo&limit=10&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'FeedPost İstek Yapısı'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface FeedPostsRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Bu gönderi kimliğinden sonraki gönderileri döndür. İlk sayfa için atlayın. Böyle bir gönderi yoksa pagination-id-not-found hatası verir. **/
    afterId?: string
    /** Varsayılan 10. Maksimum 1000. **/
    limit?: number
    /** Yalnızca bu etiketlere sahip gönderileri döndür. Birden fazla etiket için parametreyi tekrarlayın. **/
    tags?: string[]
}
[inline-code-end]

[inline-code-attrs-start title = 'FeedPost Yanıt Yapısı'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface FeedPostsResponse {
    status: 'success' | 'failed'
    /** Başarısızlık durumunda dahil edilir. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'limit-invalid' | 'pagination-id-not-found' | 'internal'
    /** Başarısızlık durumunda dahil edilir. **/
    reason?: string
    /** Her gönderinin _id yerine bir id değeri vardır. **/
    feedPosts: FeedPost[]
}
[inline-code-end]