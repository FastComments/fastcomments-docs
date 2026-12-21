[api-resource-header-start name = 'Page Migrations'; route = 'POST /api/v1/pages/migrations'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Ova ruta premešta komentare i stranice sa jednog `urlId` ili domena na drugi, isto kao [alat za migraciju domena](/guide-migrations.html#migrating-domains) u kontrolnoj tabli. Do 100 migracija može biti poslato po zahtevu. Izvršavaju se redosledom kojim su date, tako da `a` na `b` pa zatim `b` na `c` radi.

Svaka migracija ima `type`:

- `urlId` premešta stranicu čiji je `urlId` tačno `from`. `post-1` se ne poklapa sa `post-10`.
- `domain` vrši find/replace vrednosti `from` unutar svakog `urlId` i `url`, i ažurira `domain` svakog komentara. Obe vrednosti moraju biti domen, kao `old.example.com`.

Komentari, stranica, reakcije stranice, glasovi, notifikacije i pretplate se sve premeštaju. Ako stranica već postoji na `to`, dve stranice se spajaju.

Migracija se izvršava kao batch posao. Odgovor sadrži `batchJobId`. Proveravajte [`GET /api/v1/batch-jobs/:id`](#batch-job-get-by-id) da biste pratili njegov napredak. Kada se posao završi, ima rezultat za svaku migraciju i `undoId` koji možete proslediti na [`POST /api/v1/pages/migrations/:undoId/undo`](#pages-migrations-undo-post) u roku od 90 dana.

Zahtev se validira pre nego što bilo šta bude stavljeno u red. Ako je bilo koja migracija nevažeća, ceo zahtev pada sa `422` i ništa se ne izvršava.

Stavljanje migracije u red ne košta ništa. Kada se posao završi, košta `1` kredit po `1000` premeštenih komentara, sa minimumom od `1`.

[inline-code-attrs-start title = 'Primer cURL zahteva za migracije stranica'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request POST \
  --url 'https://fastcomments.com/api/v1/pages/migrations?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
	"migrations": [
		{"from": "old-post-id", "to": "new-post-id", "type": "urlId"},
		{"from": "old.example.com", "to": "new.example.com", "type": "domain"}
	]
}'
[inline-code-end]

[inline-code-attrs-start title = 'Struktura zahteva za migracije stranica'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PageMigrationsQueryParams {
    tenantId: string
    API_KEY: string
}

interface PageMigrationsBody {
    /** Izvršavaju se datim redosledom. Najviše 100. **/
    migrations: PageMigration[]
}

interface PageMigration {
    /** Najviše 1000 znakova. Vodeći i prateći razmaci se uklanjaju. **/
    from: string
    /** Mora biti različito od "from". Najviše 1000 znakova. **/
    to: string
    /** "urlId" poklapa samo tačan urlId. "domain" vrši find/replace vrednosti unutar svakog urlId i url. **/
    type: 'urlId' | 'domain'
}
[inline-code-end]

[inline-code-attrs-start title = 'Struktura odgovora za migracije stranica'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PageMigrationsResponse {
    status: 'success' | 'failed'
    /** Uključeno pri neuspehu. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-migrations' | 'too-many-migrations' | 'invalid-migration' | 'internal'
    /** Uključeno pri neuspehu. Za invalid-migration, ovo navodi indeks prve nevažeće migracije. **/
    reason?: string
    /** Prosledite na GET /api/v1/batch-jobs/:id za napredak i rezultat. **/
    batchJobId?: string
}
[inline-code-end]

#### Napomene

- Poslovi za jednog tenanta izvršavaju se jedan po jedan, najstariji prvo. Druga migracija čeka da se prva završi.
- `PATCH /api/v1/pages/:id` sa novim `urlId` menja samo stranicu, a ne njene komentare. Koristite ovu rutu da premeštete komentare stranice.