[api-resource-header-start name = 'Page Migrations'; route = 'POST /api/v1/pages/migrations/:undoId/undo'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Ova ruta poništava svaku migraciju iz jednog posla [`POST /api/v1/pages/migrations`](#pages-migrations-post). `undoId` preuzmite iz završenog posla migracije putem [`GET /api/v1/batch-jobs/:id`](#batch-job-get-by-id). `undoId` može se koristiti 90 dana i samo jednom.

Poništavanje se izvodi kao batch posao, isto kao i migracija, a odgovor sadrži njegov `batchJobId`. Kada je posao završen, njegov `pageMigrationUndoResult` izvještava:

- `restored`: zapisi vraćeni na vrijednosti koje su imali prije migracije.
- `skipped`: zapisi koji su ostavljeni netaknuti jer su se promijenili nakon migracije ili više ne postoje. Kasnija izmjena nikada nije prebrisana.
- `notRestorable`: zapisi koje je migracija izbrisala prilikom spajanja dvije stranice ili uklanjanja dupliciranih page reactova. Oni se ne mogu vratiti.

Migracije se poništavaju od najnovije prema najstarijoj, tako da se lanac poput `a` na `b` nakon čega slijedi `b` na `c` odmotava natrag na `a`. Posao migracije koji je djelomično zakazao i dalje se može poništiti, čime se poništavaju promjene koje je napravio prije neuspjeha.

Stavljanje poništavanja u red ne košta ništa. Kada se posao završi, košta `1` kredit po `1000` vraćenih zapisa, s minimumom od `1`.

[inline-code-attrs-start title = 'Primjer cURL zahtjeva za poništavanje migracija stranica'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request POST \
  --url 'https://fastcomments.com/api/v1/pages/migrations/my-undo-id/undo?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Struktura zahtjeva za poništavanje migracija stranica'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface UndoPageMigrationsQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Struktura odgovora za poništavanje migracija stranica'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface UndoPageMigrationsResponse {
    status: 'success' | 'failed'
    /**
     * Uključeno u slučaju neuspjeha.
     * undo-not-found (404): nijedna migracija nema ovaj undoId, ili je stariji od 90 dana.
     * already-undone (409) i undo-in-progress (409): migracija je već poništena, ili je poništavanje u redu čekanja ili u tijeku.
     **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'undo-not-found' | 'already-undone' | 'undo-in-progress' | 'internal'
    /** Uključeno u slučaju neuspjeha. **/
    reason?: string
    /** Proslijedite na GET /api/v1/batch-jobs/:id za napredak i rezultat. **/
    batchJobId?: string
}
[inline-code-end]