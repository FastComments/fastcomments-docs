[api-resource-header-start name = 'FeedPost'; route = 'GET /api/v1/feed-posts'; creditsCost = 1; api-resource-header-end]

Извлича публикации от емисия, най-новите първо. Пагинацията е базирана на курсор: подайте `id` на последната получена публикация като
`afterId`, за да получите следващата страница.

Струва един кредит на всеки десет върнати публикации, с минимум един кредит.

[inline-code-attrs-start title = 'Пример за FeedPost с cURL'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/feed-posts?tenantId=demo&limit=10&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Структура на заявката FeedPost'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface FeedPostsRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Връща публикации след този идентификатор на публикация. Пропуснете за първата страница. Връща грешка pagination-id-not-found, ако такава публикация не съществува. **/
    afterId?: string
    /** По подразбиране е 10. Максимум 1000. **/
    limit?: number
    /** Връща само публикации с тези тагове. Повторете параметъра за повече от един таг. **/
    tags?: string[]
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура на отговора FeedPost'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface FeedPostsResponse {
    status: 'success' | 'failed'
    /** Включва се при неуспех. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'limit-invalid' | 'pagination-id-not-found' | 'internal'
    /** Включва се при неуспех. **/
    reason?: string
    /** Всяка публикация има id вместо _id. **/
    feedPosts: FeedPost[]
}
[inline-code-end]