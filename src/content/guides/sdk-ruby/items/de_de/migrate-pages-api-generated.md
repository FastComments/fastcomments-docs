Stellt einen Batch-Job in die Warteschlange, der Kommentare, Seiten und zugehörige Datensätze von einer urlId oder Domain auf eine andere verschiebt.
"urlId"-Migrationen matchen nur die exakte urlId. "domain"-Migrationen suchen und ersetzen den Wert in jeder urlId und url.
Rufen Sie GET /api/v1/batch-jobs/{batchJobId} ab: Sobald der Vorgang abgeschlossen ist, enthält er die Ergebnisse der einzelnen Migrationen und eine undoId.

## Parameter

| Name | Typ | Ort | Erforderlich | Beschreibung |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja |  |

## Antwort

Gibt zurück: [`QueuePageMigrationJobAPIResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/queue_page_migration_job_api_response.rb)

## Beispiel

[inline-code-attrs-start title = 'migrate_pages Beispiel'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# setup authorization
FastCommentsClient.configure do |config|
  # Configure API key authorization: api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # Uncomment the following line to set a prefix for the API key, e.g. 'Bearer' (defaults to nil)
  # config.api_key_prefix['x-api-key'] = 'Bearer'
end

api_instance = FastCommentsClient::DefaultApi.new
tenant_id = 'tenant_id_example' # String | 
migrate_api_pages_data = FastCommentsClient::MigrateAPIPagesData.new({migrations: [FastCommentsClient::PageMigration.new({from: 'from_example', to: 'to_example', type: FastCommentsClient::PageMigrationType::URL_ID})]}) # MigrateAPIPagesData | 

begin
  
  result = api_instance.migrate_pages(tenant_id, migrate_api_pages_data)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->migrate_pages: #{e}"
end
[inline-code-end]