[api-resource-header-start name = 'FeedPost'; route = 'GET /api/v1/feed-posts'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Отримує публікації у стрічці, спочатку найновіші. Пагінація базується на курсорах: передайте `id` останньої отриманої публікації як
`afterId`, щоб отримати наступну сторінку.

Вартість — один кредит за кожні десять повернутих публікацій, мінімум один кредит.

[inline-code-attrs-start title = 'Приклад cURL для FeedPost'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/feed-posts?tenantId=demo&limit=10&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Структура запиту FeedPost'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface FeedPostsRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Повертати публікації після цього id публікації. Пропустіть для першої сторінки. Помилка pagination-id-not-found, якщо такої публікації немає. **/
    afterId?: string
    /** За замовчуванням 10. Максимум 1000. **/
    limit?: number
    /** Повертати лише публікації з цими тегами. Повторіть параметр для кількох тегів. **/
    tags?: string[]
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура відповіді FeedPost'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface FeedPostsResponse {
    status: 'success' | 'failed'
    /** Включається у разі помилки. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'limit-invalid' | 'pagination-id-not-found' | 'internal'
    /** Включається у разі помилки. **/
    reason?: string
    /** Кожна публікація має id замість _id. **/
    feedPosts: FeedPost[]
}
[inline-code-end]