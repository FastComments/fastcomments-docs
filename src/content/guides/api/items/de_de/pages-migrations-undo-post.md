[api-resource-header-start name = 'Page Migrations'; route = 'POST /api/v1/pages/migrations/:undoId/undo'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Diese Route macht alle Migrationen eines [`POST /api/v1/pages/migrations`](#pages-migrations-post)-Jobs rückgängig. Die `undoId` erhalten Sie vom abgeschlossenen Migrationsjob über [`GET /api/v1/batch-jobs/:id`](#batch-job-get-by-id). Eine `undoId` kann 90 Tage lang und nur einmal verwendet werden.

Die Rückgängigmachung läuft als Batch-Job ab, genau wie die Migration, und die Antwort enthält deren `batchJobId`. Sobald der Job abgeschlossen ist, meldet `pageMigrationUndoResult`:

- `restored`: Datensätze, die auf ihre Werte von vor der Migration zurückgesetzt wurden.
- `skipped`: Datensätze, die unverändert blieben, weil sie sich nach der Migration geändert haben oder nicht mehr existieren. Eine spätere Änderung wird niemals überschrieben.
- `notRestorable`: Datensätze, die die Migration beim Zusammenführen zweier Seiten oder beim Entfernen doppelter Seiten-Reactions gelöscht hat. Diese können nicht wiederhergestellt werden.

Migrationen werden rückgängig gemacht, beginnend mit der neuesten, sodass eine Kette wie `a` nach `b` gefolgt von `b` nach `c` zurück bis zu `a` aufgelöst wird. Ein Migrationsjob, der auf halbem Weg fehlgeschlagen ist, kann dennoch rückgängig gemacht werden, wodurch die vor dem Fehlschlag vorgenommenen Änderungen zurückgesetzt werden.

Das Einreihen einer Rückgängigmachung kostet nichts. Bei Abschluss des Jobs kostet es `1` Credit pro `1000` wiederhergestellter Datensätze, mit einem Minimum von `1`.

[inline-code-attrs-start title = 'Undo Page Migrations cURL Beispiel'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request POST \
  --url 'https://fastcomments.com/api/v1/pages/migrations/my-undo-id/undo?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Undo Page Migrations Anfragestruktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface UndoPageMigrationsQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Undo Page Migrations Antwortstruktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface UndoPageMigrationsResponse {
    status: 'success' | 'failed'
    /**
     * Im Fehlerfall enthalten.
     * undo-not-found (404): keine Migration hat diese undoId, oder sie ist älter als 90 Tage.
     * already-undone (409) und undo-in-progress (409): die Migration wurde bereits rückgängig gemacht, oder eine Rückgängigmachung davon ist in der Warteschlange oder läuft.
     **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'undo-not-found' | 'already-undone' | 'undo-in-progress' | 'internal'
    /** Im Fehlerfall enthalten. **/
    reason?: string
    /** An GET /api/v1/batch-jobs/:id übergeben, um Fortschritt und Ergebnis zu erhalten. **/
    batchJobId?: string
}
[inline-code-end]