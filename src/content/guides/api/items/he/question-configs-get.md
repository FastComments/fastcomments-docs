[api-resource-header-start name = 'QuestionConfig'; route = 'GET /api/v1/question-configs'; creditsCost = 1; creditsVary = true; api-resource-header-end]

מסלול זה מחזיר עד 1000 אובייקטי `QuestionConfig` בכל פעם, בעימוד (pagination). העלות היא 1 עבור כל 100 אובייקטים. הם ממוינים לפי טקסט השאלה בסדר עולה (שדה `question`).

[inline-code-attrs-start title = 'דוגמת QuestionConfig'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/question-configs?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'מבנה בקשת QuestionConfig'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface QuestionConfigRequestByIdQueryParams {
    tenantId: string
    API_KEY: string
    /** לצורך עימוד. מתחיל מ-0. **/
    skip?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'מבנה תשובת QuestionConfig'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface QuestionConfigByIdResponse {
    status: 'success' | 'failed'
    /** נכלל במקרה של כישלון. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** נכלל במקרה של כישלון. **/
    reason?: string
    questionConfigs: QuestionConfig[]
}
[inline-code-end]