[api-resource-header-start name = 'Page Migrations'; route = 'POST /api/v1/pages/migrations'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Esta ruta mueve comentarios y páginas de un `urlId` o dominio a otro, igual que la [herramienta de migración de dominios](/guide-migrations.html#migrating-domains) del panel de control. Se pueden enviar hasta 100 migraciones por solicitud. Se ejecutan en el orden indicado, por lo que `a` a `b` seguido de `b` a `c` funciona.

Cada migración tiene un `type`:

- `urlId` mueve la página cuyo `urlId` es exactamente `from`. `post-1` no coincide con `post-10`.
- `domain` busca y reemplaza `from` dentro de cada `urlId` y `url`, y actualiza el `domain` de cada comentario. Ambos valores deben ser un dominio, como `old.example.com`.

Los comentarios, la página, las reacciones de la página, los votos, las notificaciones y las suscripciones se mueven todos. Si ya existe una página en `to`, las dos páginas se fusionan.

La migración se ejecuta como un trabajo por lotes. La respuesta contiene un `batchJobId`. Consulta [`GET /api/v1/batch-jobs/:id`](#batch-job-get-by-id) para seguir su progreso. Una vez finalizado el trabajo, tiene un resultado por migración y un `undoId` que puedes pasar a [`POST /api/v1/pages/migrations/:undoId/undo`](#pages-migrations-undo-post) dentro de los 90 días.

La solicitud se valida antes de que se ponga nada en cola. Si alguna migración no es válida, toda la solicitud falla con un `422` y no se ejecuta nada.

Poner en cola una migración no cuesta nada. Cuando el trabajo termina, cuesta `1` crédito por cada `1000` comentarios migrados, con un mínimo de `1`.

[inline-code-attrs-start title = 'Ejemplo de cURL de migraciones de páginas'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request POST \
  --url 'https://fastcomments.com/api/v1/pages/migrations?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
	"migrations": [
		{"from": "old-post-id", "to": "new-post-id", "type": "urlId"},
		{"from": "old.example.com", "to": "new.example.com", "type": "domain"}
	]
}'
[inline-code-end]

[inline-code-attrs-start title = 'Estructura de la solicitud de migraciones de páginas'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PageMigrationsQueryParams {
    tenantId: string
    API_KEY: string
}

interface PageMigrationsBody {
    /** Se ejecutan en el orden indicado. Máximo 100. **/
    migrations: PageMigration[]
}

interface PageMigration {
    /** Máximo 1000 caracteres. Los espacios en blanco al inicio y al final se eliminan. **/
    from: string
    /** Debe ser diferente de "from". Máximo 1000 caracteres. **/
    to: string
    /** "urlId" solo coincide con el urlId exacto. "domain" busca y reemplaza el valor dentro de cada urlId y url. **/
    type: 'urlId' | 'domain'
}
[inline-code-end]

[inline-code-attrs-start title = 'Estructura de la respuesta de migraciones de páginas'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PageMigrationsResponse {
    status: 'success' | 'failed'
    /** Incluido en caso de fallo. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-migrations' | 'too-many-migrations' | 'invalid-migration' | 'internal'
    /** Incluido en caso de fallo. Para invalid-migration, indica el índice de la primera migración no válida. **/
    reason?: string
    /** Pásalo a GET /api/v1/batch-jobs/:id para el progreso y el resultado. **/
    batchJobId?: string
}
[inline-code-end]

#### Notas

- Los trabajos de un mismo tenant se ejecutan de uno en uno, el más antiguo primero. Una segunda migración espera a que la primera termine.
- `PATCH /api/v1/pages/:id` con un nuevo `urlId` solo cambia la página, no sus comentarios. Usa esta ruta para mover los comentarios de una página.