[api-resource-header-start name = 'Page'; route = 'GET /api/v1/pages/by-url-id'; creditsCost = 1; api-resource-header-end]

Las páginas individuales se pueden obtener mediante su `urlId` correspondiente. Esto puede ser útil para consultar títulos de páginas o recuentos de comentarios.

Para obtener los recuentos de comentarios de muchas páginas a la vez, utilice el [endpoint de recuento de comentarios masivo](/guide-comment-count-widgets.html#comment-count-apis), que acepta hasta 2,000 valores de `urlId` en una sola llamada.

[inline-code-attrs-start title = 'Ejemplo de cURL de página por URL ID'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/pages/by-url-id?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=example-id-or-url'
[inline-code-end]

[inline-code-attrs-start title = 'Estructura de la solicitud de página por URL ID'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesRequestQueryParams {
    tenantId: string
    API_KEY: string
    urlId: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Estructura de la respuesta de página por URL ID'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesResponse {
    status: 'success' | 'failed'
    /** Incluido en caso de fallo. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id'
    /** Incluido en caso de fallo. **/
    reason?: string
    page?: Page[] | null
}
[inline-code-end]

#### Consejo útil

Recuerde codificar en URI los valores como el `urlId`.