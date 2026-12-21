[api-resource-header-start name = 'QuestionConfig'; route = 'GET /api/v1/question-configs'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Този маршрут връща до 1000 обекта `QuestionConfig` наведнъж, с пагинация. Цената е 1 кредит на всеки 100 обекта. Те са
сортирани по текста на въпроса във възходящ ред (полето `question`).

[inline-code-attrs-start title = 'Пример за QuestionConfig'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/question-configs?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Структура на заявката QuestionConfig'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface QuestionConfigRequestByIdQueryParams {
    tenantId: string
    API_KEY: string
    /** За пагинация. Започва от 0. **/
    skip?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура на отговора QuestionConfig'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface QuestionConfigByIdResponse {
    status: 'success' | 'failed'
    /** Включва се при неуспех. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Включва се при неуспех. **/
    reason?: string
    questionConfigs: QuestionConfig[]
}
[inline-code-end]