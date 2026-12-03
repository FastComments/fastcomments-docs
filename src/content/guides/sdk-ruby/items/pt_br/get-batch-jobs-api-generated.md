Os trabalhos em lote do tenant (importações, exportações, migrações de páginas...), do mais recente para o mais antigo.

## Parâmetros

| Nome | Tipo | Local | Obrigatório | Descrição |
|------|------|----------|----------|-------------|
| tenantId | string | query | Sim |  |
| type | string | query | Não | Apenas trabalhos deste tipo, por exemplo migrate-pages. |
| status | string | query | Não | Apenas trabalhos neste status: requested, running, success ou failed. |
| skip | integer | query | Não | Quantos trabalhos pular, para paginação. |

## Resposta

Retorna: [`GetBatchJobsAPIResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_batch_jobs_api_response.rb)

## Exemplo

[inline-code-attrs-start title = 'Exemplo de get_batch_jobs'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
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
opts = {
  type: 'type_example', # String | Apenas trabalhos deste tipo, por exemplo migrate-pages.
  status: 'status_example', # String | Apenas trabalhos neste status: requested, running, success ou failed.
  skip: 56 # Integer | Quantos trabalhos pular, para paginação.
}

begin
  
  result = api_instance.get_batch_jobs(tenant_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->get_batch_jobs: #{e}"
end
[inline-code-end]