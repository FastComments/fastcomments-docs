[api-resource-header-start name = 'AuditLog'; route = 'GET /api/v1/audit-logs'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Esta API utiliza paginación, proporcionada por los parámetros `skip`, `limit`, `before` y `after`. Los AuditLogs se devuelven en páginas de `1000` por defecto, con un `limit` máximo de `10000`, ordenados por `when` e `id`. Las páginas son grandes porque este endpoint se suele usar para volcar el historial en lugar de navegar por él de forma interactiva.

Cada `100` registros devueltos tiene un coste de `1` crédito.

Por defecto, recibirá una lista con **los elementos más recientes primero**. De esta forma, puede comenzar consultando con `skip=0` y paginar hasta encontrar el último registro que haya consumido.

Alternativamente, puede ordenar del más antiguo al más nuevo y paginar hasta que no queden más registros.

La ordenación se puede realizar estableciendo `order` en `ASC` o `DESC`. El valor por defecto es `DESC`.

Es posible consultar por fecha mediante `before` y `after` como marcas de tiempo con milisegundos. `before` y `after` NO son inclusivos, y cualquiera de los dos puede usarse por separado.

## Encontrar qué le sucedió a una persona

Cada evento registra quién lo realizó (`username`, `userId`, `ip`) y, por separado, sobre qué se realizó. `targetLabel` es una etiqueta legible por humanos para ese objeto, por ejemplo `jsmith (jsmith@example.com)`, y `targetId` es su identificador. Use `target` para una búsqueda de subcadena sin distinción de mayúsculas en la etiqueta cuando conozca el nombre o el correo electrónico de una persona pero no su identificador.

Las eliminaciones capturan la etiqueta en el momento del evento, por lo que un usuario o moderador eliminado aún puede identificarse después de que el registro subyacente haya desaparecido.

## Tenants gestionados

Si su tenant gestiona otros tenants, establezca `includeManagedTenants=true` para devolver los eventos de su tenant y de todos los tenants que gestiona en una sola respuesta. El `tenantId` de cada registro devuelto le indica de qué tenant proviene.

[inline-code-attrs-start title = 'Ejemplo de cURL de AuditLog'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/audit-logs?tenantId=demo&API_KEY=DEMO_API_SECRET&skip=0&order=ASC&before=123&after=456'
[inline-code-end]

[inline-code-attrs-start title = 'Estructura de la petición AuditLog'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface AuditLogsRequestQueryParams {
    tenantId: string
    API_KEY: string
    order?: 'ASC' | 'DESC'
    /** Máximo 10000. Por defecto 1000. **/
    limit?: number
    skip?: number
    before?: number
    after?: number
    /** Solo eventos realizados por este nombre de usuario. **/
    username?: string
    /** Solo eventos desde esta dirección IP. **/
    ip?: string
    /** Solo eventos de este tipo. **/
    crudType?: 'c' | 'r' | 'u' | 'd' | 'login'
    /** Solo eventos de este recurso, p. ej. User o Moderator. **/
    resourceName?: string
    /** Solo eventos cuyo objeto afectado tenga este id. **/
    targetId?: string
    /** Coincidencia de subcadena sin distinción de mayúsculas en la etiqueta del objeto afectado. **/
    target?: string
    /** Devolver también eventos de los tenants que este tenant gestiona. **/
    includeManagedTenants?: boolean
}
[inline-code-end]

[inline-code-attrs-start title = 'Estructura de la respuesta AuditLog'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface AuditLogsResponse {
    status: 'success' | 'failed'
    /** Incluido en caso de fallo. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'invalid-limit' | 'invalid-skip'
    /** Incluido en caso de fallo. **/
    reason?: string
    /** ¡Los registros! **/
    auditLogs: AuditLog[]
}
[inline-code-end]