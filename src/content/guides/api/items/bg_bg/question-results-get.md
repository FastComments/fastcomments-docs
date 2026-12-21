[api-resource-header-start name = 'QuestionResults'; route = 'GET /api/v1/question-results'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Този маршрут връща до 1000 обекта `QuestionResults` наведнъж, с пагинация. Цената е 1 кредит на всеки 100 обекта. Резултатите са
сортирани по `createdAt`, във възходящ ред. Можете да филтрирате по различни параметри.

[inline-code-attrs-start title = 'Пример за QuestionResults'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/question-results?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Структура на заявката QuestionResults'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface QuestionResultsRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** За пагинация. Започва от 0. **/
    skip?: number
    /** За пагинация. **/
    limit?: number
    /** Вземане на резултатите от конкретна страница. **/
    urlId?: string
    /** Вземане на резултатите от конкретен потребител. **/
    userId?: string
    startDate?: string | number
    questionId?: string | string[]
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура на отговора QuestionResults'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface QuestionResultsResponse {
    status: 'success' | 'failed'
    /** Включва се при неуспех. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Включва се при неуспех. **/
    reason?: string
    questionResults: QuestionResults[]
}
[inline-code-end]