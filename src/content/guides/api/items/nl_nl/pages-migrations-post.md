[api-resource-header-start name = 'Page Migrations'; route = 'POST /api/v1/pages/migrations'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Deze route verplaatst reacties en pagina's van de ene `urlId` of domein naar het andere, hetzelfde als de [Domein Migratietool](/guide-migrations.html#migrating-domains) in het dashboard. Er kunnen maximaal 100 migraties per verzoek worden verzonden. Ze worden uitgevoerd in de opgegeven volgorde, dus `a` naar `b` gevolgd door `b` naar `c` werkt.

Elke migratie heeft een `type`:

- `urlId` verplaatst de pagina waarvan de `urlId` exact `from` is. `post-1` komt niet overeen met `post-10`.
- `domain` zoekt en vervangt `from` in elke `urlId` en `url`, en werkt de `domain` van elke reactie bij. Beide waarden moeten een domein zijn, zoals `old.example.com`.

Reacties, de pagina, pagina-reacties, stemmen, meldingen en abonnementen worden allemaal verplaatst. Als er al een pagina bestaat op `to`, worden de twee pagina's samengevoegd.

De migratie wordt uitgevoerd als een batchtaak. Het antwoord bevat een `batchJobId`. Poll [`GET /api/v1/batch-jobs/:id`](#batch-job-get-by-id) om de voortgang te volgen. Zodra de taak klaar is, bevat deze een resultaat per migratie, en een `undoId` die je binnen 90 dagen kunt doorgeven aan [`POST /api/v1/pages/migrations/:undoId/undo`](#pages-migrations-undo-post).

Het verzoek wordt gevalideerd voordat er iets in de wachtrij wordt geplaatst. Als een migratie ongeldig is, mislukt het hele verzoek met een `422` en wordt er niets uitgevoerd.

Het in de wachtrij plaatsen van een migratie kost niets. Wanneer de taak is voltooid, kost dit `1` credit per `1000` verplaatste reacties, met een minimum van `1`.

[inline-code-attrs-start title = 'Page Migrations cURL Voorbeeld'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = 'Page Migrations Verzoekstructuur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PageMigrationsQueryParams {
    tenantId: string
    API_KEY: string
}

interface PageMigrationsBody {
    /** Worden uitgevoerd in de opgegeven volgorde. Maximaal 100. **/
    migrations: PageMigration[]
}

interface PageMigration {
    /** Maximaal 1000 tekens. Voor- en achterliggende witruimte wordt verwijderd. **/
    from: string
    /** Moet verschillen van "from". Maximaal 1000 tekens. **/
    to: string
    /** "urlId" komt alleen overeen met de exacte urlId. "domain" zoekt en vervangt de waarde in elke urlId en url. **/
    type: 'urlId' | 'domain'
}
[inline-code-end]

[inline-code-attrs-start title = 'Page Migrations Antwoordstructuur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PageMigrationsResponse {
    status: 'success' | 'failed'
    /** Inbegrepen bij fout. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-migrations' | 'too-many-migrations' | 'invalid-migration' | 'internal'
    /** Inbegrepen bij fout. Bij invalid-migration wordt de index van de eerste ongeldige migratie aangegeven. **/
    reason?: string
    /** Door te geven aan GET /api/v1/batch-jobs/:id voor voortgang en het resultaat. **/
    batchJobId?: string
}
[inline-code-end]

#### Opmerkingen

- Taken voor één tenant worden één voor één uitgevoerd, oudste eerst. Een tweede migratie wacht tot de eerste klaar is.
- `PATCH /api/v1/pages/:id` met een nieuwe `urlId` wijzigt alleen de pagina, niet de reacties. Gebruik deze route om de reacties van een pagina te verplaatsen.