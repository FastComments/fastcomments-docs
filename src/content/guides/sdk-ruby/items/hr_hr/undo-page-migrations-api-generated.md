Postavlja batch posao koji poništava svaku migraciju iz jednog migrate-pages posla, od najnovije prema starijima. Dostupno 90 dana.
Zapisi promijenjeni od migracije ostaju netaknuti, tako da kasnija izmjena nikada nije prebrisana.
Anketirajte GET /api/v1/batch-jobs/{batchJobId} za brojače obnovljenih/preskočenih.

## Parametri

| Naziv | Tip | Lokacija | Obavezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Da |  |
| undoId | string | path | Da |  |

## Odgovor

Vraća: [`QueuePageMigrationJobAPIResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/queue_page_migration_job_api_response.rb)

## Primjer

[inline-code-attrs-start title = 'undo_page_migrations primjer'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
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
undo_id = 'undo_id_example' # String | 

begin
  
  result = api_instance.undo_page_migrations(tenant_id, undo_id)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->undo_page_migrations: #{e}"
end
[inline-code-end]