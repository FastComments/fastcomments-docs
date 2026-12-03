Kolejkuje zadanie wsadowe, które przenosi komentarze, strony i powiązane rekordy z jednego urlId lub domeny do innego.
Migracje "urlId" dopasowują tylko dokładny urlId. Migracje "domain" wyszukują/zastępują wartość w każdym urlId i url.
Odpytuj GET /api/v1/batch-jobs/{batchJobId}: po zakończeniu zawiera wyniki poszczególnych migracji oraz undoId.

## Parametry

| Nazwa | Typ | Lokalizacja | Wymagany | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Tak |  |

## Odpowiedź

Zwraca: [`QueuePageMigrationJobAPIResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/queue_page_migration_job_api_response.rb)

## Przykład

[inline-code-attrs-start title = 'Przykład migrate_pages'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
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