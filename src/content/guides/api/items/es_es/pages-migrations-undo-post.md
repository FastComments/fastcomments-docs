[api-resource-header-start name = 'Page Migrations'; route = 'POST /api/v1/pages/migrations/:undoId/undo'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Esta ruta revierte todas las migraciones de un trabajo de [`POST /api/v1/pages/migrations`](#pages-migrations-post). Obtén el `undoId` del trabajo de migración finalizado con [`GET /api/v1/batch-jobs/:id`](#batch-job-get-by-id). Un `undoId` se puede usar durante 90 días, y solo una vez.

La reversión se ejecuta como un trabajo por lotes, igual que la migración, y la respuesta contiene su `batchJobId`. Una vez que el trabajo termina, su `pageMigrationUndoResult` informa:

- `restored`: registros devueltos a sus valores anteriores a la migración.
- `skipped`: registros que se dejaron intactos porque cambiaron después de la migración, o porque ya no existen. Una edición posterior nunca se sobrescribe.
- `notRestorable`: registros que la migración eliminó al fusionar dos páginas, o al eliminar reacciones de página duplicadas. Estos no se pueden recuperar.

Las migraciones se revierten de la más reciente a la más antigua, por lo que una cadena como de `a` a `b` seguida de `b` a `c` se deshace de vuelta a `a`. Un trabajo de migración que falló a mitad de camino también se puede revertir, lo que deshace los cambios que realizó antes de fallar.

Poner en cola una reversión no cuesta nada. Cuando el trabajo finaliza, cuesta `1` crédito por cada `1000` registros restaurados, con un mínimo de `1`.

[inline-code-attrs-start title = 'Ejemplo de cURL para revertir migraciones de páginas'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request POST \
  --url 'https://fastcomments.com/api/v1/pages/migrations/my-undo-id/undo?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Estructura de la solicitud de reversión de migraciones de páginas'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface UndoPageMigrationsQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Estructura de la respuesta de reversión de migraciones de páginas'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface UndoPageMigrationsResponse {
    status: 'success' | 'failed'
    /**
     * Incluido en caso de fallo.
     * undo-not-found (404): ninguna migración tiene este undoId, o tiene más de 90 días.
     * already-undone (409) y undo-in-progress (409): la migración ya fue revertida, o una reversión de ella está en cola o en ejecución.
     **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'undo-not-found' | 'already-undone' | 'undo-in-progress' | 'internal'
    /** Incluido en caso de fallo. **/
    reason?: string
    /** Pásalo a GET /api/v1/batch-jobs/:id para el progreso y el resultado. **/
    batchJobId?: string
}
[inline-code-end]