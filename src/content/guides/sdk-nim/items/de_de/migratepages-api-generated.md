Stellt einen Batch-Job in die Warteschlange, der Kommentare, Seiten und zugehörige Datensätze von einer urlId oder Domain auf eine andere verschiebt.
"urlId"-Migrationen matchen nur die exakte urlId. "domain"-Migrationen suchen und ersetzen den Wert in jeder urlId und url.
Abfragen von GET /api/v1/batch-jobs/{batchJobId}: Sobald er abgeschlossen ist, enthält er die Ergebnisse der einzelnen Migrationen und eine undoId.

## Parameter

| Name | Typ | Erforderlich | Beschreibung |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| migrateAPIPagesData | MigrateAPIPagesData | Nein |  |

## Antwort

Gibt zurück: [`Option[QueuePageMigrationJobAPIResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_queue_page_migration_job_api_response.nim)

## Beispiel

[inline-code-attrs-start title = 'migratePages Beispiel'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (migrationResponse, httpResponse) = client.migratePages(
  tenantId = "my-tenant-123",
  migrateAPIPagesData = MigrateAPIPagesData(
    pages: @["news/article-title", "blog/my-post"],
    overwritePages: true
  )
)

if httpResponse.status == "200 OK":
  if migrationResponse.isSome:
    let jobResponse = migrationResponse.get()
    echo "Migration job queued: ", jobResponse.status
else:
  echo "Migration request failed: ", httpResponse.status
[inline-code-end]