Grupni poslovi stanara (uvozi, izvozi, migracije stranica...), od najnovijih.

## Parametri

| Naziv | Tip | Lokacija | Obavezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Da |  |
| type | string | query | Ne | Samo poslovi ovog tipa, npr. migrate-pages. |
| status | string | query | Ne | Samo poslovi u ovom statusu: requested, running, success ili failed. |
| skip | integer | query | Ne | Koliko poslova preskočiti, za paginaciju. |

## Odgovor

Vraća: [`GetBatchJobsAPIResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_batch_jobs_api_response.rb)

## Primjer

[inline-code-attrs-start title = 'get_batch_jobs primjer'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# postavljanje autorizacije
FastCommentsClient.configure do |config|
  # Konfiguriraj API ključ autorizaciju: api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # Otkomentiraj sljedeću liniju za postavljanje prefiksa API ključa, npr. 'Bearer' (zadano je nil)
  # config.api_key_prefix['x-api-key'] = 'Bearer'
end

api_instance = FastCommentsClient::DefaultApi.new
tenant_id = 'tenant_id_example' # String | 
opts = {
  type: 'type_example', # String | Samo poslovi ovog tipa, npr. migrate-pages.
  status: 'status_example', # String | Samo poslovi u ovom statusu: requested, running, success ili failed.
  skip: 56 # Integer | Koliko poslova preskočiti, za paginaciju.
}

begin
  
  result = api_instance.get_batch_jobs(tenant_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->get_batch_jobs: #{e}"
end
[inline-code-end]