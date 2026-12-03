Comentários recentes exatamente no formato usado pelas entregas de webhook, para construir integrações (por exemplo, dados de exemplo do Zapier). Cada evento entrega o mesmo objeto de comentário, então `event` só precisa ser válido.

## Parâmetros

| Nome | Tipo | Local | Obrigatório | Descrição |
|------|------|----------|----------|-------------|
| tenantId | string | query | Sim |  |
| event | string | query | Não |  |
| limit | number | query | Não |  |

## Resposta

Retorna: [`GetWebhookSamplePayloadsResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_webhook_sample_payloads_response.rb)

## Exemplo

[inline-code-attrs-start title = 'Exemplo de get_webhook_sample_payloads'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# configuração da autorização
FastCommentsClient.configure do |config|
  # Configura a autorização via chave de API: api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # Descomente a linha a seguir para definir um prefixo para a chave de API, ex.: 'Bearer' (o padrão é nil)
  # config.api_key_prefix['x-api-key'] = 'Bearer'
end

api_instance = FastCommentsClient::DefaultApi.new
tenant_id = 'tenant_id_example' # String | 
opts = {
  event: FastCommentsClient::WebhookEventName::COMMENT_CREATED, # WebhookEventName | 
  limit: 1.2 # Float | 
}

begin
  
  result = api_instance.get_webhook_sample_payloads(tenant_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->get_webhook_sample_payloads: #{e}"
end
[inline-code-end]