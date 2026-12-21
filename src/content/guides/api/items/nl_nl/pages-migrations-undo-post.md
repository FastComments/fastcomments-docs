[api-resource-header-start name = 'Page Migrations'; route = 'POST /api/v1/pages/migrations/:undoId/undo'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Dit endpoint maakt elke migratie van één [`POST /api/v1/pages/migrations`](#pages-migrations-post)-taak ongedaan. Haal de `undoId` op uit de voltooide migratietaak met [`GET /api/v1/batch-jobs/:id`](#batch-job-get-by-id). Een `undoId` kan 90 dagen lang worden gebruikt, en slechts één keer.

De undo wordt uitgevoerd als een batch job, net als de migratie, en het antwoord bevat de bijbehorende `batchJobId`. Zodra de taak klaar is, rapporteert de `pageMigrationUndoResult`:

- `restored`: records die zijn teruggezet naar hun waarden van vóór de migratie.
- `skipped`: records die met rust zijn gelaten omdat ze na de migratie zijn gewijzigd, of niet meer bestaan. Een latere bewerking wordt nooit overschreven.
- `notRestorable`: records die door de migratie zijn verwijderd bij het samenvoegen van twee pagina's, of bij het verwijderen van dubbele page reacts. Deze kunnen niet worden teruggehaald.

Migraties worden in omgekeerde volgorde ongedaan gemaakt, van nieuw naar oud, dus een keten zoals `a` naar `b` gevolgd door `b` naar `c` wordt teruggewikkeld tot `a`. Een migratietaak die halverwege is mislukt, kan alsnog ongedaan worden gemaakt, waarbij de wijzigingen die vóór het mislukken zijn aangebracht worden teruggedraaid.

Het in de wachtrij zetten van een undo kost niets. Wanneer de taak klaar is, kost dit `1` credit per `1000` herstelde records, met een minimum van `1`.

[inline-code-attrs-start title = 'Undo Page Migrations cURL Voorbeeld'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request POST \
  --url 'https://fastcomments.com/api/v1/pages/migrations/my-undo-id/undo?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Undo Page Migrations Verzoekstructuur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface UndoPageMigrationsQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Undo Page Migrations Antwoordstructuur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface UndoPageMigrationsResponse {
    status: 'success' | 'failed'
    /**
     * Inbegrepen bij fouten.
     * undo-not-found (404): geen migratie heeft deze undoId, of deze is ouder dan 90 dagen.
     * already-undone (409) en undo-in-progress (409): de migratie is al ongedaan gemaakt, of een undo ervan staat in de wachtrij of wordt uitgevoerd.
     **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'undo-not-found' | 'already-undone' | 'undo-in-progress' | 'internal'
    /** Inbegrepen bij fouten. **/
    reason?: string
    /** Geef door aan GET /api/v1/batch-jobs/:id voor de voortgang en het resultaat. **/
    batchJobId?: string
}
[inline-code-end]