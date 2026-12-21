[api-resource-header-start name = 'QuestionConfig'; route = 'GET /api/v1/question-configs'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Esta ruta devuelve hasta 1000 objetos `QuestionConfig` a la vez, paginados. El coste es 1 por cada 100 objetos. Se
ordenan por el texto de la pregunta de forma ascendente (campo `question`).

[inline-code-attrs-start title = 'Ejemplo de QuestionConfig'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/question-configs?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Estructura de la petición QuestionConfig'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface QuestionConfigRequestByIdQueryParams {
    tenantId: string
    API_KEY: string
    /** Para paginación. Empieza en 0. **/
    skip?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'Estructura de la respuesta QuestionConfig'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface QuestionConfigByIdResponse {
    status: 'success' | 'failed'
    /** Incluido en caso de fallo. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Incluido en caso de fallo. **/
    reason?: string
    questionConfigs: QuestionConfig[]
}
[inline-code-end]