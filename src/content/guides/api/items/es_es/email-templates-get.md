[api-resource-header-start name = 'EmailTemplate'; route = 'GET /api/v1/email-templates'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Esta API utiliza paginación, proporcionada por el parámetro de consulta `page`. Los EmailTemplates se devuelven en páginas de `100`, ordenados por `createdAt` y luego por `id`.

El costo se basa en el número de plantillas de correo electrónico devueltas, con un costo de `1 crédito por cada 10` plantillas de correo electrónico devueltas, con un mínimo de `1`.

[inline-code-attrs-start title = 'Ejemplo de cURL de EmailTemplate'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/email-templates?tenantId=demo&page=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Estructura de la Solicitud de EmailTemplate'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface EmailTemplatesRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** La página a obtener, comenzando desde 0. **/
    page: number
}
[inline-code-end]

[inline-code-attrs-start title = 'Estructura de la Respuesta de EmailTemplate'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface EmailTemplatesResponse {
    status: 'success' | 'failed'
    /** Incluido en caso de fallo. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Incluido en caso de fallo. **/
    reason?: string
    emailTemplates: EmailTemplate[]
}
[inline-code-end]