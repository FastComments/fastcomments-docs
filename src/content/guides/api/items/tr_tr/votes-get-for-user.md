[api-resource-header-start name = 'Vote'; route = 'GET /api/v1/votes/for-user'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Belirli bir `urlId` için bir kullanıcının bıraktığı oyları getirmenizi sağlar. FastComments.com veya `SSO User` olabilecek herhangi bir kullanıcı olan bir `userId` parametresi alır.

Maliyet, döndürülen oy sayısına bağlıdır; döndürülen her `1000 oy için 1 kredi` tutarındadır ve minimum `1` kredidir.

Bu, bir kullanıcının bir yoruma oy verip vermediğini göstermek istiyorsanız kullanışlıdır. Yorumları çekerken, aynı `urlId` ile kullanıcı için bu API'yi aynı anda çağırmanız yeterlidir.

Anonim oylama kullanıyorsanız, bunun yerine `anonUserId` parametresini geçirmeniz gerekir.

[inline-code-attrs-start title = 'Kullanıcı Oyları cURL Örneği'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/votes/for-user?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=test&userId=some-user-id'
[inline-code-end]

[inline-code-attrs-start title = 'Anonim Kullanıcı Oyları cURL Örneği'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/votes/for-user?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=test&anonUserId=some-user-id'
[inline-code-end]

Anonim oyların `appliedAuthorizedVotes` listesinde görüneceğini unutmayın. API anahtarı ile API üzerinden oluşturuldukları için yetkilendirilmiş olarak kabul edilirler.

[inline-code-attrs-start title = 'Kullanıcı Oyları İstek Yapısı'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesForUserRequestQueryParams {
    tenantId: string
    API_KEY: string
    urlId: string
    userId?: string
    anonUserId?: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Kullanıcı Oyları Yanıt Yapısı'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesForUserResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id' | 'invalid-user-id'
    /** Included on failure. **/
    reason?: string
    /** Authorized, verified votes, applied to their corresponding comments. **/
    appliedAuthorizedVotes: Vote[]
    /** Votes pending verification, not yet applied to their corresponding comments. **/
    pendingVotes: Vote[]
}
[inline-code-end]