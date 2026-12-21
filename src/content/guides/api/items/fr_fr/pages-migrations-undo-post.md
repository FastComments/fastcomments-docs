[api-resource-header-start name = 'Page Migrations'; route = 'POST /api/v1/pages/migrations/:undoId/undo'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Cette route annule toutes les migrations d'une tâche [`POST /api/v1/pages/migrations`](#pages-migrations-post). Récupérez le `undoId` de la tâche de migration terminée avec [`GET /api/v1/batch-jobs/:id`](#batch-job-get-by-id). Un `undoId` peut être utilisé pendant 90 jours, et une seule fois.

L'annulation s'exécute comme une tâche par lots, de la même manière que la migration, et la réponse contient son `batchJobId`. Une fois la tâche terminée, son `pageMigrationUndoResult` indique :

- `restored` : enregistrements remis à leurs valeurs d'avant la migration.
- `skipped` : enregistrements laissés intacts car ils ont été modifiés après la migration, ou n'existent plus. Une modification ultérieure n'est jamais écrasée.
- `notRestorable` : enregistrements supprimés par la migration lors de la fusion de deux pages, ou de la suppression de réactions de page en double. Ils ne peuvent pas être récupérés.

Les migrations sont annulées de la plus récente à la plus ancienne, ainsi une chaîne comme `a` vers `b` suivie de `b` vers `c` est déroulée jusqu'à revenir à `a`. Une tâche de migration qui a échoué en cours de route peut toujours être annulée, ce qui inverse les modifications qu'elle a effectuées avant l'échec.

La mise en file d'attente d'une annulation ne coûte rien. Lorsque la tâche se termine, elle coûte `1` crédit par tranche de `1000` enregistrements restaurés, avec un minimum de `1`.

[inline-code-attrs-start title = 'Exemple cURL d\'annulation des migrations de pages'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request POST \
  --url 'https://fastcomments.com/api/v1/pages/migrations/my-undo-id/undo?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Structure de la requête d\'annulation des migrations de pages'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface UndoPageMigrationsQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Structure de la réponse d\'annulation des migrations de pages'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface UndoPageMigrationsResponse {
    status: 'success' | 'failed'
    /**
     * Incluse en cas d'échec.
     * undo-not-found (404) : aucune migration ne possède ce undoId, ou il date de plus de 90 jours.
     * already-undone (409) et undo-in-progress (409) : la migration a déjà été annulée, ou une annulation est en file d'attente ou en cours.
     **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'undo-not-found' | 'already-undone' | 'undo-in-progress' | 'internal'
    /** Incluse en cas d'échec. **/
    reason?: string
    /** À passer à GET /api/v1/batch-jobs/:id pour la progression et le résultat. **/
    batchJobId?: string
}
[inline-code-end]