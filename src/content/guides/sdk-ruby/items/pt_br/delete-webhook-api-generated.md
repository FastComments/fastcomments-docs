Unsubscribes (REST hook unsubscribe). Apenas assinaturas criadas através desta API podem ser excluídas aqui; webhooks gerenciados pelo dashboard são editados no dashboard.

## Parâmetros

| Nome | Tipo | Local | Obrigatório | Descrição |
|------|------|----------|----------|-------------|
| tenantId | string | query | Sim |  |
| id | string | path | Sim |  |

## Resposta

Retorna: [`APIEmptyResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/api_empty_response.rb)

## Exemplo

[inline-code-attrs-start title = 'Exemplo de delete_webhook'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# configuração da autorização
FastCommentsClient.configure do |config|
  # Configure a autorização via chave de API: api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # Descomente a linha seguinte para definir um prefixo para a chave de API, ex.: 'Bearer' (o padrão é nil)
  # config.api_key_prefix['x-api-key'] = 'Bearer'
end

api_instance = FastCommentsClient::DefaultApi.new
tenant_id = 'tenant_id_example' # String | 
id = 'id_example' # String | 

begin
  
  result = api_instance.delete_webhook(tenant_id, id)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->delete_webhook: #{e}"
end
[inline-code-end]