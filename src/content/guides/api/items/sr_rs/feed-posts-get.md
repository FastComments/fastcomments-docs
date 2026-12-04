[api-resource-header-start name = 'FeedPost'; route = 'GET /api/v1/feed-posts'; creditsCost = 1; api-resource-header-end]

Преузима објаве из фида, од најновијих ка најстаријим. Пагинација је заснована на курсору: проследите `id` последње примљене објаве као
`afterId` да бисте добили следећу страницу.

Кошта један кредит на сваких десет враћених објава, са минимумом од једног кредита.

[inline-code-attrs-start title = 'FeedPost cURL пример'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/feed-posts?tenantId=demo&limit=10&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'FeedPost структура захтева'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface FeedPostsRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Враћа објаве после ове идентификације објаве. Изоставите за прву страницу. Не успева са pagination-id-not-found када таква објава не постоји. **/
    afterId?: string
    /** Подразумевано 10. Максимум 1000. **/
    limit?: number
    /** Враћа само објаве са овим ознакама. Поновите параметар за више од једне ознаке. **/
    tags?: string[]
}
[inline-code-end]

[inline-code-attrs-start title = 'FeedPost структура одговора'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface FeedPostsResponse {
    status: 'success' | 'failed'
    /** Укључено у случају неуспеха. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'limit-invalid' | 'pagination-id-not-found' | 'internal'
    /** Укључено у случају неуспеха. **/
    reason?: string
    /** Свака објава има id уместо _id. **/
    feedPosts: FeedPost[]
}
[inline-code-end]