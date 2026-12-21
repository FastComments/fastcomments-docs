[api-resource-header-start name = 'Page Migrations'; route = 'POST /api/v1/pages/migrations/:undoId/undo'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Ova ruta poništava svaku migraciju iz jednog posla [`POST /api/v1/pages/migrations`](#pages-migrations-post). `undoId` preuzmite iz završenog posla migracije putem [`GET /api/v1/batch-jobs/:id`](#batch-job-get-by-id). `undoId` može da se koristi 90 dana, i samo jednom.

Poništavanje se izvršava kao batch posao, isto kao i migracija, i odgovor sadrži njegov `batchJobId`. Kada se posao završi, njegov `pageMigrationUndoResult` prijavljuje:

- `restored`: zapisi vraćeni na vrednosti koje su imali pre migracije.
- `skipped`: zapisi koji su ostavljeni netaknuti jer su promenjeni nakon migracije, ili više ne postoje. Kasnija izmena nikada nije pregazena.
- `notRestorable`: zapisi koje je migracija obrisala prilikom spajanja dve stranice, ili uklanjanja dupliranih page reacts. Oni se ne mogu vratiti.

Migracije se poništavaju od najnovije ka najstarijoj, tako da se lanac poput `a` na `b` praćen sa `b` na `c` odmotava nazad do `a`. Posao migracije koji je pao na pola puta i dalje može da se poništi, čime se vraćaju promene koje je napravio pre nego što je pao.

Stavljanje poništavanja u red ne košta ništa. Kada se posao završi, košta `1` kredit po `1000` vraćenih zapisa, sa minimumom od `1`.

[inline-code-attrs-start title = 'Primer cURL zahteva za poništavanje migracija stranica'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request POST \
  --url 'https://fastcomments.com/api/v1/pages/migrations/my-undo-id/undo?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Struktura zahteva za poništavanje migracija stranica'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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
     * Uključeno u slučaju neuspeha.
     * undo-not-found (404): nijedna migracija nema ovaj undoId, ili je stariji od 90 dana.
     * already-undone (409) i undo-in-progress (409): migracija je već poništena, ili je poništavanje u redu ili u toku.
     **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'undo-not-found' | 'already-undone' | 'undo-in-progress' | 'internal'
    /** Uključeno u slučaju neuspeha. **/
    reason?: string
    /** Prosledite GET /api/v1/batch-jobs/:id za napredak i rezultat. **/
    batchJobId?: string
}
[inline-code-end]