[api-resource-header-start name = 'Page Migrations'; route = 'POST /api/v1/pages/migrations'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Ova ruta premješta komentare i stranice s jednog `urlId` ili domene na drugi, isto kao [alat za migraciju domena](/guide-migrations.html#migrating-domains) u nadzornoj ploči. Do 100 migracija može se poslati po zahtjevu. Izvršavaju se u zadanom redoslijedu, pa `a` na `b` nakon čega slijedi `b` na `c` radi ispravno.

Svaka migracija ima `type`:

- `urlId` premješta stranicu čiji je `urlId` točno `from`. `post-1` ne odgovara `post-10`.
- `domain` traži i zamjenjuje `from` unutar svakog `urlId` i `url`, te ažurira `domain` svakog komentara. Obje vrijednosti moraju biti domena, poput `old.example.com`.

Komentari, stranica, reakcije stranice, glasovi, obavijesti i pretplate sve se premještaju. Ako stranica već postoji na `to`, dvije stranice se spajaju.

Migracija se izvršava kao batch posao. Odgovor sadrži `batchJobId`. Ispitujte [`GET /api/v1/batch-jobs/:id`](#batch-job-get-by-id) za praćenje napretka. Kada je posao završen, ima rezultat za svaku migraciju te `undoId` koji možete proslijediti na [`POST /api/v1/pages/migrations/:undoId/undo`](#pages-migrations-undo-post) u roku od 90 dana.

Zahtjev se provjerava prije nego što se išta stavi u red. Ako je bilo koja migracija neispravna, cijeli zahtjev pada s greškom `422` i ništa se ne izvršava.

Stavljanje migracije u red ne košta ništa. Kada se posao završi, košta `1` kredit po `1000` premještenih komentara, s minimumom od `1`.

[inline-code-attrs-start title = 'Primjer cURL zahtjeva za migracije stranica'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = 'Struktura zahtjeva za migracije stranica'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PageMigrationsQueryParams {
    tenantId: string
    API_KEY: string
}

interface PageMigrationsBody {
    /** Izvršavaju se u zadanom redoslijedu. Najviše 100. **/
    migrations: PageMigration[]
}

interface PageMigration {
    /** Najviše 1000 znakova. Početni i završni razmaci se uklanjaju. **/
    from: string
    /** Mora biti različito od "from". Najviše 1000 znakova. **/
    to: string
    /** "urlId" odgovara samo točnom urlId. "domain" traži i zamjenjuje vrijednost unutar svakog urlId i url. **/
    type: 'urlId' | 'domain'
}
[inline-code-end]

[inline-code-attrs-start title = 'Struktura odgovora za migracije stranica'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PageMigrationsResponse {
    status: 'success' | 'failed'
    /** Uključeno u slučaju greške. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-migrations' | 'too-many-migrations' | 'invalid-migration' | 'internal'
    /** Uključeno u slučaju greške. Za invalid-migration, ovo navodi indeks prve neispravne migracije. **/
    reason?: string
    /** Proslijedite na GET /api/v1/batch-jobs/:id za napredak i rezultat. **/
    batchJobId?: string
}
[inline-code-end]

#### Napomene

- Poslovi za jednog stanara izvršavaju se jedan po jedan, najstariji prvi. Druga migracija čeka da prva završi.
- `PATCH /api/v1/pages/:id` s novim `urlId` mijenja samo stranicu, a ne njezine komentare. Koristite ovu rutu za premještanje komentara stranice.