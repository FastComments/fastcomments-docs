Accoda un job batch che sposta commenti, pagine e record correlati da un urlId o dominio a un altro.
Le migrazioni "urlId" corrispondono solo all'urlId esatto. Le migrazioni "domain" trovano/sostituiscono il valore all'interno di ogni urlId e url.
Interroga con GET /api/v1/batch-jobs/{batchJobId}: una volta completato, contiene i risultati per ogni migrazione e un undoId.

## Parametri

| Nome | Tipo | Posizione | Obbligatorio | Descrizione |
|------|------|----------|----------|-------------|
| tenantId | string | query | Sì |  |

## Risposta

Restituisce: [`QueuePageMigrationJobAPIResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/queue_page_migration_job_api_response.rb)

## Esempio

[inline-code-attrs-start title = 'Esempio di migrate_pages'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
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