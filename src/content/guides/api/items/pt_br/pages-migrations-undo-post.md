[api-resource-header-start name = 'Page Migrations'; route = 'POST /api/v1/pages/migrations/:undoId/undo'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Esta rota reverte todas as migrações de um job de [`POST /api/v1/pages/migrations`](#pages-migrations-post). Obtenha o `undoId` do job de migração finalizado com [`GET /api/v1/batch-jobs/:id`](#batch-job-get-by-id). Um `undoId` pode ser usado por 90 dias, e apenas uma vez.

O undo é executado como um job em lote, da mesma forma que a migração, e a resposta contém o seu `batchJobId`. Quando o job é concluído, o seu `pageMigrationUndoResult` reporta:

- `restored`: registros devolvidos aos seus valores anteriores à migração.
- `skipped`: registros deixados intactos porque foram alterados após a migração, ou não existem mais. Uma edição posterior nunca é sobrescrita.
- `notRestorable`: registros que a migração excluiu ao mesclar duas páginas, ou ao remover reacts de página duplicados. Estes não podem ser recuperados.

As migrações são revertidas das mais recentes para as mais antigas, então uma cadeia como `a` para `b` seguida de `b` para `c` é desfeita de volta até `a`. Um job de migração que falhou parcialmente ainda pode ser desfeito, o que reverte as alterações feitas antes da falha.

Enfileirar um undo não custa nada. Quando o job é concluído, custa `1` crédito por `1000` registros restaurados, com um mínimo de `1`.

[inline-code-attrs-start title = 'Exemplo cURL de Undo de Migrações de Página'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request POST \
  --url 'https://fastcomments.com/api/v1/pages/migrations/my-undo-id/undo?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Estrutura da Requisição de Undo de Migrações de Página'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface UndoPageMigrationsQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Estrutura da Resposta de Undo de Migrações de Página'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface UndoPageMigrationsResponse {
    status: 'success' | 'failed'
    /**
     * Incluído em caso de falha.
     * undo-not-found (404): nenhuma migração possui este undoId, ou ele tem mais de 90 dias.
     * already-undone (409) e undo-in-progress (409): a migração já foi desfeita, ou um undo dela está na fila ou em execução.
     **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'undo-not-found' | 'already-undone' | 'undo-in-progress' | 'internal'
    /** Incluído em caso de falha. **/
    reason?: string
    /** Passe para GET /api/v1/batch-jobs/:id para obter o progresso e o resultado. **/
    batchJobId?: string
}
[inline-code-end]