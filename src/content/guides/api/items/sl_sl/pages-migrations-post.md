[api-resource-header-start name = 'Page Migrations'; route = 'POST /api/v1/pages/migrations'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Ta ruta premakne komentarje in strani z enega `urlId` ali domene na drugega, enako kot [orodje za migracijo domen](/guide-migrations.html#migrating-domains) v nadzorni plošči. Na zahtevo je mogoče poslati do 100 migracij. Izvedejo se v podanem vrstnem redu, zato `a` na `b` sledi `b` na `c` deluje.

Vsaka migracija ima `type`:

- `urlId` premakne stran, katere `urlId` je točno `from`. `post-1` se ne ujema z `post-10`.
- `domain` poišče in zamenja `from` v vsakem `urlId` in `url`, ter posodobi `domain` vsakega komentarja. Obe vrednosti morata biti domeni, kot je `old.example.com`.

Komentarji, stran, reakcije strani, glasovi, obvestila in naročnine se vse premaknejo. Če stran na `to` že obstaja, se strani združita.

Migracija se izvede kot paketno opravilo. Odgovor vsebuje `batchJobId`. Preglejte [`GET /api/v1/batch-jobs/:id`](#batch-job-get-by-id), da sledite napredku. Ko je opravilo končano, ima rezultat za vsako migracijo in `undoId`, ki ga lahko posredujete [`POST /api/v1/pages/migrations/:undoId/undo`](#pages-migrations-undo-post) v 90 dneh.

Zahteva se validira, preden se karkoli postavi v vrsto. Če je katera koli migracija neveljavna, celotna zahteva ne uspe s `422` in nič se ne izvede.

Postavitev migracije v vrsto nič ne stane. Ko se opravilo konča, stane `1` kredit na `1000` prenešenih komentarjev, z minimumom `1`.

[inline-code-attrs-start title = 'Primer cURL za migracije strani'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = 'Struktura zahteve za migracije strani'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PageMigrationsQueryParams {
    tenantId: string
    API_KEY: string
}

interface PageMigrationsBody {
    /** Izvedejo se v podanem vrstnem redu. Največ 100. **/
    migrations: PageMigration[]
}

interface PageMigration {
    /** Največ 1000 znakov. Začetni in končni presledki so odstranjeni. **/
    from: string
    /** Morala se razlikovati od "from". Največ 1000 znakov. **/
    to: string
    /** "urlId" se ujema samo z natančnim urlId. "domain" poišče in zamenja vrednost v vsakem urlId in url. **/
    type: 'urlId' | 'domain'
}
[inline-code-end]

[inline-code-attrs-start title = 'Struktura odgovora za migracije strani'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PageMigrationsResponse {
    status: 'success' | 'failed'
    /** Vključeno ob napaki. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-migrations' | 'too-many-migrations' | 'invalid-migration' | 'internal'
    /** Vključeno ob napaki. Za invalid-migration to imenuje indeks prve neveljavne migracije. **/
    reason?: string
    /** Posredujete GET /api/v1/batch-jobs/:id za napredek in rezultat. **/
    batchJobId?: string
}
[inline-code-end]

#### Opombe

- Opravila za enega najemnika se izvajajo eno naenkrat, najstarejše najprej. Druga migracija čaka, da se prva konča.
- `PATCH /api/v1/pages/:id` z novim `urlId` spremeni samo stran, ne njenih komentarjev. Uporabite to ruto za premik komentarjev strani.