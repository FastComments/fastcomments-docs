[api-resource-header-start name = 'Page Migrations'; route = 'POST /api/v1/pages/migrations/:undoId/undo'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Ta pot prekliče vse migracije iz enega posla [`POST /api/v1/pages/migrations`](#pages-migrations-post). Vrednost `undoId` pridobite iz zaključenega posla migracije prek [`GET /api/v1/batch-jobs/:id`](#batch-job-get-by-id). `undoId` je veljaven 90 dni in ga je mogoče uporabiti samo enkrat.

Preklic teče kot paketni posel, enako kot migracija, in odgovor vsebuje njegov `batchJobId`. Ko je posel končan, `pageMigrationUndoResult` poroča:

- `restored`: zapisi, ki so bili vrnjeni na vrednosti izpred migracije.
- `skipped`: zapisi, ki so bili puščeni pri miru, ker so se po migraciji spremenili ali ne obstajajo več. Kasnejša sprememba ni nikoli prepisana.
- `notRestorable`: zapisi, ki jih je migracija izbrisala pri združevanju dveh strani ali pri odstranjevanju podvojenih page reacts. Teh ni mogoče obnoviti.

Migracije se prekličejo od najnovejše proti najstarejši, zato se veriga, kot je `a` v `b` in nato `b` v `c`, odvije nazaj do `a`. Posel migracije, ki je spodletel na polovici, je še vedno mogoče preklicati, kar povrne spremembe, ki jih je opravil pred spodletom.

Vrsta preklica ne stane nič. Ko se posel zaključi, stane `1` kredit na `1000` obnovljenih zapisov, z najmanj `1`.

[inline-code-attrs-start title = 'Primer cURL za preklic migracij strani'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request POST \
  --url 'https://fastcomments.com/api/v1/pages/migrations/my-undo-id/undo?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Struktura zahteve za preklic migracij strani'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface UndoPageMigrationsQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Struktura odgovora za preklic migracij strani'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface UndoPageMigrationsResponse {
    status: 'success' | 'failed'
    /**
     * Vključeno ob napaki.
     * undo-not-found (404): nobena migracija nima tega undoId, ali je starejša od 90 dni.
     * already-undone (409) in undo-in-progress (409): migracija je bila že preklicana, ali je preklic v vrsti ali v teku.
     **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'undo-not-found' | 'already-undone' | 'undo-in-progress' | 'internal'
    /** Vključeno ob napaki. **/
    reason?: string
    /** Posredujte na GET /api/v1/batch-jobs/:id za napredek in rezultat. **/
    batchJobId?: string
}
[inline-code-end]