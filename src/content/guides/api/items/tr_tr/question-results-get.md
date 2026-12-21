[api-resource-header-start name = 'QuestionResults'; route = 'GET /api/v1/question-results'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Bu rota, sayfalanmış şekilde bir seferde 1000 adede kadar `QuestionResults` nesnesi döndürür. Maliyet her 100 nesne için 1 kredidir. Sonuçlar `createdAt` alanına göre artan şekilde sıralanır. Çeşitli parametrelerle filtreleyebilirsiniz.

[inline-code-attrs-start title = 'QuestionResults Örneği'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/question-results?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'QuestionResults İstek Yapısı'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface QuestionResultsRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Sayfalama için. 0'dan başlar. **/
    skip?: number
    /** Sayfalama için. **/
    limit?: number
    /** Sonuçları belirli bir sayfadan alır. **/
    urlId?: string
    /** Sonuçları belirli bir kullanıcıdan alır. **/
    userId?: string
    startDate?: string | number
    questionId?: string | string[]
}
[inline-code-end]

[inline-code-attrs-start title = 'QuestionResults Yanıt Yapısı'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface QuestionResultsResponse {
    status: 'success' | 'failed'
    /** Başarısızlık durumunda dahil edilir. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Başarısızlık durumunda dahil edilir. **/
    reason?: string
    questionResults: QuestionResults[]
}
[inline-code-end]