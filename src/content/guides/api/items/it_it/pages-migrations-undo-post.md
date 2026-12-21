[api-resource-header-start name = 'Page Migrations'; route = 'POST /api/v1/pages/migrations/:undoId/undo'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Questa route annulla ogni migrazione di un singolo job [`POST /api/v1/pages/migrations`](#pages-migrations-post). Ottieni l'`undoId` dal job di migrazione completato tramite [`GET /api/v1/batch-jobs/:id`](#batch-job-get-by-id). Un `undoId` può essere utilizzato per 90 giorni, e solo una volta.

L'annullamento viene eseguito come batch job, allo stesso modo della migrazione, e la risposta contiene il suo `batchJobId`. Una volta completato il job, il suo `pageMigrationUndoResult` riporta:

- `restored`: record riportati ai loro valori precedenti alla migrazione.
- `skipped`: record lasciati invariati perché modificati dopo la migrazione, o perché non esistono più. Una modifica successiva non viene mai sovrascritta.
- `notRestorable`: record eliminati dalla migrazione durante l'unione di due pagine, o la rimozione di page reacts duplicati. Questi non possono essere recuperati.

Le migrazioni vengono annullate dalla più recente, quindi una catena come da `a` a `b` seguita da `b` a `c` viene riportata indietro fino ad `a`. Un job di migrazione fallito a metà può comunque essere annullato, il che ripristina le modifiche apportate prima del fallimento.

Mettere in coda un annullamento non costa nulla. Al termine del job, il costo è di `1` credito per ogni `1000` record ripristinati, con un minimo di `1`.

[inline-code-attrs-start title = 'Esempio cURL di annullamento migrazioni pagine'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request POST \
  --url 'https://fastcomments.com/api/v1/pages/migrations/my-undo-id/undo?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Struttura della richiesta di annullamento migrazioni pagine'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface UndoPageMigrationsQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Struttura della risposta di annullamento migrazioni pagine'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface UndoPageMigrationsResponse {
    status: 'success' | 'failed'
    /**
     * Incluso in caso di fallimento.
     * undo-not-found (404): nessuna migrazione ha questo undoId, oppure è più vecchio di 90 giorni.
     * already-undone (409) e undo-in-progress (409): la migrazione è già stata annullata, oppure un annullamento è in coda o in esecuzione.
     **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'undo-not-found' | 'already-undone' | 'undo-in-progress' | 'internal'
    /** Incluso in caso di fallimento. **/
    reason?: string
    /** Passare a GET /api/v1/batch-jobs/:id per lo stato di avanzamento e il risultato. **/
    batchJobId?: string
}
[inline-code-end]