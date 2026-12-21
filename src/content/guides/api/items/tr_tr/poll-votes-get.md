[api-resource-header-start name = 'PollVote'; route = 'GET /api/v1/poll-votes'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Bir anketin sayılarının arkasındaki bireysel oyları, eskiden yeniye doğru listeler. Döndürülen her 100 oy için bir kredi.

Bir anket bir yoruma aittir, bu nedenle oylar tek tek anket bazında okunur ve `commentId` zorunludur. `voterId` ile bir kişinin nasıl oy verdiğini kontrol ederek veya `optionId` ile belirli bir seçeneği seçen herkesi listeleyerek aramayı daraltabilirsiniz.

Çağrı başına en fazla 1000 oy döndürülür. Daha fazlasına sayfa sayfa geçmek için `skip` kullanın.

Anketin `privacy` ayarına saygı gösterilir: anonim bir anketin oyları okunamaz ve istek `poll-anonymous` hatasıyla başarısız olur. Ayrıntılar için `PollVote` yapısına bakın.

[inline-code-attrs-start title = 'PollVotes Get cURL Örneği'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/poll-votes?tenantId=demo&API_KEY=DEMO_API_SECRET&commentId=comment-id'
[inline-code-end]

[inline-code-attrs-start title = 'PollVotes Get İstek Yapısı'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PollVotesGetQueryParams {
    tenantId: string
    API_KEY: string
    commentId: string
    voterId?: string
    optionId?: string
    skip?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'PollVotes Get Yanıt Yapısı'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PollVotesGetResponse {
    status: 'success' | 'failed'
    /** Başarısızlık durumunda dahil edilir. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-comment-id' | 'poll-not-found' | 'poll-anonymous'
    /** Başarısızlık durumunda dahil edilir. **/
    reason?: string
    pollVotes: PollVote[]
}
[inline-code-end]

### Seçenek Başına Oy Sayma

Sonuçları elde etmek için bunları toplamanıza gerek yok - anket kendi sayılarını taşır. Anketi bunun yerine
`GET /api/v1/polls/:commentId` ile okuyun ve kimin oy verdiğini bilmeniz gerektiğinde bu API'yi kullanın.

### Bir Sayfadaki Her Anket

Sayfa genelinde oy listeleme yoktur. Tüm bir sayfa hakkında rapor oluşturmak için, her yorumun anketini ve sayılarını döndüren
`GET /api/v1/comments` ile yorumlarını alın ve ardından önem verdiğiniz anketlerin oylarını okuyun.