Postavi paketni posel (batch job), ki premakne komentarje, strani in povezane zapise z enega urlId ali domene na drugega.
Migracije "urlId" se ujemajo samo z natančnim urlId. Migracije "domain" poiščejo/zamenjajo vrednost znotraj vsakega urlId in url.
Anketiraj GET /api/v1/batch-jobs/{batchJobId}: ko je končan, vsebuje rezultate za vsako migracijo in undoId.

## Parametri

| Ime | Vrsta | Lokacija | Obvezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Da |  |

## Odgovor

Vrne: [`QueuePageMigrationJobAPIResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/queue_page_migration_job_api_response.rb)

## Primer

[inline-code-attrs-start title = 'Primer migrate_pages'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# nastavitev avtorizacije
FastCommentsClient.configure do |config|
  # Konfiguriraj avtorizacijo z API ključem: api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # Odkomentiraj naslednjo vrstico za nastavitev predpone API ključa, npr. 'Bearer' (privzeto nil)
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