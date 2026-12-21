[api-resource-header-start name = 'Page Migrations'; route = 'POST /api/v1/pages/migrations'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Denne rute flytter kommentarer og sider fra én `urlId` eller domæne til et andet, på samme måde som [Domain Migration-værktøjet](/guide-migrations.html#migrating-domains) i dashboardet. Op til 100 migreringer kan sendes pr. anmodning. De udføres i den angivne rækkefølge, så `a` til `b` efterfulgt af `b` til `c` virker.

Hver migrering har en `type`:

- `urlId` flytter siden, hvis `urlId` er præcis `from`. `post-1` matcher ikke `post-10`.
- `domain` finder og erstatter `from` i alle `urlId` og `url`, og opdaterer `domain` for hver kommentar. Begge værdier skal være et domæne, f.eks. `old.example.com`.

Kommentarer, siden, side-reaktioner, stemmer, notifikationer og abonnementer flyttes alle. Hvis der allerede findes en side på `to`, flettes de to sider.

Migreringen kører som et batch-job. Svaret indeholder en `batchJobId`. Poll [`GET /api/v1/batch-jobs/:id`](#batch-job-get-by-id) for at følge dens fremskridt. Når jobbet er færdigt, har det et resultat pr. migrering samt en `undoId`, som du kan sende til [`POST /api/v1/pages/migrations/:undoId/undo`](#pages-migrations-undo-post) inden for 90 dage.

Anmodningen valideres, før noget sættes i kø. Hvis en migrering er ugyldig, fejler hele anmodningen med en `422`, og intet udføres.

Det koster ingenting at sætte en migrering i kø. Når jobbet er færdigt, koster det `1` kredit pr. `1000` migrerede kommentarer, med et minimum på `1`.

[inline-code-attrs-start title = 'Eksempel på cURL for Page Migrations'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = 'Anmodningsstruktur for Page Migrations'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PageMigrationsQueryParams {
    tenantId: string
    API_KEY: string
}

interface PageMigrationsBody {
    /** Udføres i den angivne rækkefølge. Højst 100. **/
    migrations: PageMigration[]
}

interface PageMigration {
    /** Højst 1000 tegn. Foranstillet og efterstillet whitespace fjernes. **/
    from: string
    /** Skal være forskellig fra "from". Højst 1000 tegn. **/
    to: string
    /** "urlId" matcher kun den præcise urlId. "domain" finder og erstatter værdien i alle urlId og url. **/
    type: 'urlId' | 'domain'
}
[inline-code-end]

[inline-code-attrs-start title = 'Svarstruktur for Page Migrations'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PageMigrationsResponse {
    status: 'success' | 'failed'
    /** Inkluderet ved fejl. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-migrations' | 'too-many-migrations' | 'invalid-migration' | 'internal'
    /** Inkluderet ved fejl. For invalid-migration angives indekset for den første ugyldige migrering. **/
    reason?: string
    /** Send til GET /api/v1/batch-jobs/:id for fremskridt og resultatet. **/
    batchJobId?: string
}
[inline-code-end]

#### Bemærkninger

- Job for én tenant kører én ad gangen, ældste først. En anden migrering venter på, at den første er færdig.
- `PATCH /api/v1/pages/:id` med en ny `urlId` ændrer kun siden, ikke dens kommentarer. Brug denne rute til at flytte en sides kommentarer.