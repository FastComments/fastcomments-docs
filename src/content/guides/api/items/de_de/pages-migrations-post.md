[api-resource-header-start name = 'Page Migrations'; route = 'POST /api/v1/pages/migrations'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Diese Route verschiebt Kommentare und Seiten von einer `urlId` oder Domain zu einer anderen, genau wie das [Domain-Migration-Tool](/guide-migrations.html#migrating-domains) im Dashboard. Pro Anfrage können bis zu 100 Migrationen gesendet werden. Sie werden in der angegebenen Reihenfolge ausgeführt, sodass `a` nach `b` gefolgt von `b` nach `c` funktioniert.

Jede Migration hat einen `type`:

- `urlId` verschiebt die Seite, deren `urlId` exakt `from` entspricht. `post-1` stimmt nicht mit `post-10` überein.
- `domain` sucht und ersetzt `from` in jeder `urlId` und `url` und aktualisiert die `domain` jedes Kommentars. Beide Werte müssen eine Domain sein, wie `old.example.com`.

Kommentare, die Seite, Seiten-Reaktionen, Stimmen, Benachrichtigungen und Abonnements werden alle verschoben. Wenn bereits eine Seite unter `to` existiert, werden die beiden Seiten zusammengeführt.

Die Migration wird als Batch-Job ausgeführt. Die Antwort enthält eine `batchJobId`. Fragen Sie [`GET /api/v1/batch-jobs/:id`](#batch-job-get-by-id) ab, um den Fortschritt zu verfolgen. Sobald der Job abgeschlossen ist, enthält er ein Ergebnis pro Migration sowie eine `undoId`, die Sie innerhalb von 90 Tagen an [`POST /api/v1/pages/migrations/:undoId/undo`](#pages-migrations-undo-post) übergeben können.

Die Anfrage wird validiert, bevor etwas in die Warteschlange gestellt wird. Wenn eine Migration ungültig ist, schlägt die gesamte Anfrage mit `422` fehl und nichts wird ausgeführt.

Das Einreihen einer Migration kostet nichts. Nach Abschluss des Jobs kostet es `1` Credit pro `1000` migrierten Kommentaren, mit einem Minimum von `1`.

[inline-code-attrs-start title = 'Page Migrations cURL-Beispiel'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = 'Page Migrations Anfragestruktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PageMigrationsQueryParams {
    tenantId: string
    API_KEY: string
}

interface PageMigrationsBody {
    /** Werden in der angegebenen Reihenfolge ausgeführt. Maximal 100. **/
    migrations: PageMigration[]
}

interface PageMigration {
    /** Maximal 1000 Zeichen. Führende und nachgestellte Leerzeichen werden entfernt. **/
    from: string
    /** Muss sich von "from" unterscheiden. Maximal 1000 Zeichen. **/
    to: string
    /** "urlId" stimmt nur mit der exakten urlId überein. "domain" sucht und ersetzt den Wert in jeder urlId und url. **/
    type: 'urlId' | 'domain'
}
[inline-code-end]

[inline-code-attrs-start title = 'Page Migrations Antwortstruktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PageMigrationsResponse {
    status: 'success' | 'failed'
    /** Bei Fehlschlag enthalten. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-migrations' | 'too-many-migrations' | 'invalid-migration' | 'internal'
    /** Bei Fehlschlag enthalten. Bei invalid-migration wird hier der Index der ersten ungültigen Migration angegeben. **/
    reason?: string
    /** An GET /api/v1/batch-jobs/:id übergeben, um Fortschritt und Ergebnis abzurufen. **/
    batchJobId?: string
}
[inline-code-end]

#### Hinweise

- Jobs für einen Tenant werden nacheinander ausgeführt, der älteste zuerst. Eine zweite Migration wartet, bis die erste abgeschlossen ist.
- `PATCH /api/v1/pages/:id` mit einer neuen `urlId` ändert nur die Seite, nicht ihre Kommentare. Verwenden Sie diese Route, um die Kommentare einer Seite zu verschieben.