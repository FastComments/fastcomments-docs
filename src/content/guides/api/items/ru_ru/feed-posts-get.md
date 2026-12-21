[api-resource-header-start name = 'FeedPost'; route = 'GET /api/v1/feed-posts'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Возвращает посты в ленте, начиная с самых новых. Пагинация основана на курсорах: передайте `id` последнего полученного поста в качестве
`afterId`, чтобы получить следующую страницу.

Стоимость — один кредит за каждые десять возвращённых постов, минимум один кредит.

[inline-code-attrs-start title = 'Пример cURL для FeedPost'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/feed-posts?tenantId=demo&limit=10&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Структура запроса FeedPost'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface FeedPostsRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Возвращать посты после этого id поста. Опустите для первой страницы. Возвращает ошибку pagination-id-not-found, если такого поста нет. **/
    afterId?: string
    /** По умолчанию 10. Максимум 1000. **/
    limit?: number
    /** Возвращать только посты с этими тегами. Повторите параметр для нескольких тегов. **/
    tags?: string[]
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура ответа FeedPost'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface FeedPostsResponse {
    status: 'success' | 'failed'
    /** Включается при ошибке. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'limit-invalid' | 'pagination-id-not-found' | 'internal'
    /** Включается при ошибке. **/
    reason?: string
    /** Каждый пост имеет id вместо _id. **/
    feedPosts: FeedPost[]
}
[inline-code-end]