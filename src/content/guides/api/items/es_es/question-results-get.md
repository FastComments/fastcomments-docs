[api-resource-header-start name = 'QuestionResults'; route = 'GET /api/v1/question-results'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Esta ruta devuelve hasta 1000 objetos `QuestionResults` a la vez, paginados. El coste es 1 por cada 100 objetos. Se
ordenan por `createdAt`, de forma ascendente. Puedes filtrar por varios parámetros.

[inline-code-attrs-start title = 'Ejemplo de QuestionResults'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/question-results?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Estructura de la petición QuestionResults'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface QuestionResultsRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Para paginación. Empieza en 0. **/
    skip?: number
    /** Para paginación. **/
    limit?: number
    /** Obtener los resultados de una página específica. **/
    urlId?: string
    /** Obtener los resultados de un usuario específico. **/
    userId?: string
    startDate?: string | number
    questionId?: string | string[]
}
[inline-code-end]

[inline-code-attrs-start title = 'Estructura de la respuesta QuestionResults'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface QuestionResultsResponse {
    status: 'success' | 'failed'
    /** Incluido en caso de fallo. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Incluido en caso de fallo. **/
    reason?: string
    questionResults: QuestionResults[]
}
[inline-code-end]