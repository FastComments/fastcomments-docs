[api-resource-header-start name = 'Page'; route = 'GET /api/v1/pages'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Actualmente solo puedes obtener todas las páginas (o una sola página mediante `/by-url-id`) asociadas a tu cuenta. Si necesitas una búsqueda más detallada, [contáctanos](https://fastcomments.com/auth/my-account/help).

El coste se basa en el número de páginas devueltas, con un coste de `1 crédito por cada 1000` páginas devueltas, con un mínimo de `1`.

Este endpoint devuelve todas las páginas en una sola respuesta, sin paginación. Si necesitas recuentos de comentarios para muchas páginas, por ejemplo para mostrarlos en una lista de artículos, usa el
[endpoint de recuento de comentarios en bloque](/guide-comment-count-widgets.html#comment-count-apis) en su lugar: devuelve los recuentos de hasta 2,000 valores de `urlId` en una sola llamada y no usa créditos de API.

[inline-code-attrs-start title = 'Ejemplo de cURL para Pages'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/pages?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Estructura de la Petición de Pages'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesRequestQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Estructura de la Respuesta de Pages'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesResponse {
    status: 'success' | 'failed'
    /** Incluido en caso de fallo. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Incluido en caso de fallo. **/
    reason?: string
    pages: Page[]
}
[inline-code-end]

#### Consejo útil

La API de `Comment` requiere un `urlId`. Puedes llamar primero a la API de `Pages` para ver cómo son los valores de `urlId` disponibles para ti.