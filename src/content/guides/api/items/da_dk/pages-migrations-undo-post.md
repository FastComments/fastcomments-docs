[api-resource-header-start name = 'Page Migrations'; route = 'POST /api/v1/pages/migrations/:undoId/undo'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Dette endpoint annullerer hver migration fra ét [`POST /api/v1/pages/migrations`](#pages-migrations-post)-job. Hent `undoId` fra det afsluttede migrationsjob med [`GET /api/v1/batch-jobs/:id`](#batch-job-get-by-id). En `undoId` kan bruges i 90 dage og kun én gang.

Annulleringen kører som et batchjob, ligesom migrationen, og svaret indeholder dets `batchJobId`. Når jobbet er færdigt, rapporterer dets `pageMigrationUndoResult`:

- `restored`: poster, der er sat tilbage til deres værdier fra før migrationen.
- `skipped`: poster, der er efterladt uændrede, fordi de blev ændret efter migrationen, eller ikke længere findes. En senere redigering bliver aldrig overskrevet.
- `notRestorable`: poster, som migrationen slettede under sammenlægning af to sider eller ved fjernelse af duplikerede side-reaktioner. Disse kan ikke gendannes.

Migrationer annulleres i omvendt rækkefølge (nyeste først), så en kæde som `a` til `b` efterfulgt af `b` til `c` rulles tilbage til `a`. Et migrationsjob, der fejlede undervejs, kan stadig annulleres, hvilket tilbagefører de ændringer, det foretog, før det fejlede.

Det koster ingenting at sætte en annullering i kø. Når jobbet afsluttes, koster det `1` kredit pr. `1000` gendannede poster, med et minimum på `1`.

[inline-code-attrs-start title = 'Eksempel på cURL-anmodning til annullering af side-migrationer'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request POST \
  --url 'https://fastcomments.com/api/v1/pages/migrations/my-undo-id/undo?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Anmodningsstruktur for annullering af side-migrationer'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface UndoPageMigrationsQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Svarsstruktur for annullering af side-migrationer'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface UndoPageMigrationsResponse {
    status: 'success' | 'failed'
    /**
     * Inkluderet ved fejl.
     * undo-not-found (404): ingen migration har denne undoId, eller den er ældre end 90 dage.
     * already-undone (409) og undo-in-progress (409): migrationen er allerede annulleret, eller en annullering af den er i kø eller kører.
     **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'undo-not-found' | 'already-undone' | 'undo-in-progress' | 'internal'
    /** Inkluderet ved fejl. **/
    reason?: string
    /** Send til GET /api/v1/batch-jobs/:id for fremskridt og resultatet. **/
    batchJobId?: string
}
[inline-code-end]