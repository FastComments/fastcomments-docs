I processi batch del tenant (importazioni, esportazioni, migrazioni di pagine...), dal più recente.

## Parametri

| Nome | Tipo | Posizione | Obbligatorio | Descrizione |
|------|------|----------|----------|-------------|
| tenantId | string | query | Sì |  |
| type | string | query | No | Solo i processi di questo tipo, ad esempio migrate-pages. |
| status | string | query | No | Solo i processi con questo stato: requested, running, success o failed. |
| skip | integer | query | No | Quanti processi saltare, per la paginazione. |

## Risposta

Restituisce: [`GetBatchJobsAPIResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_batch_jobs_api_response.rb)

## Esempio

[inline-code-attrs-start title = 'Esempio di get_batch_jobs'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# configurazione dell'autorizzazione
FastCommentsClient.configure do |config|
  # Configura l'autorizzazione con API key: api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # Decommenta la riga seguente per impostare un prefisso per la API key, ad esempio 'Bearer' (predefinito: nil)
  # config.api_key_prefix['x-api-key'] = 'Bearer'
end

api_instance = FastCommentsClient::DefaultApi.new
tenant_id = 'tenant_id_example' # String | 
opts = {
  type: 'type_example', # String | Solo i processi di questo tipo, ad esempio migrate-pages.
  status: 'status_example', # String | Solo i processi con questo stato: requested, running, success o failed.
  skip: 56 # Integer | Quanti processi saltare, per la paginazione.
}

begin
  
  result = api_instance.get_batch_jobs(tenant_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->get_batch_jobs: #{e}"
end
[inline-code-end]