Comentários recentes exatamente no formato usado pelas entregas de webhook, para construir integrações (por exemplo, dados de exemplo do Zapier). Cada evento entrega o mesmo objeto de comentário, então `event` só precisa ser válido.

## Parâmetros

| Nome | Tipo | Local | Obrigatório | Descrição |
|------|------|----------|----------|-------------|
| tenantId | string | query | Sim |  |
| event | string | query | Não |  |
| limit | number | query | Não |  |

## Resposta

Retorna: [`GetWebhookSamplePayloadsResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_webhook_sample_payloads_response.py)

## Exemplo

[inline-code-attrs-start title = 'Exemplo de get_webhook_sample_payloads'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.api.default_api import GetWebhookSamplePayloadsOptions
from client.models.get_webhook_sample_payloads_response import GetWebhookSamplePayloadsResponse
from client.models.webhook_event_name import WebhookEventName
from client.rest import ApiException
from pprint import pprint

# Definir o host é opcional e o padrão é https://fastcomments.com
# Consulte configuration.py para ver a lista de todos os parâmetros de configuração suportados.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# O cliente deve configurar os parâmetros de autenticação e autorização
# de acordo com a política de segurança do servidor da API.
# Exemplos para cada método de autenticação são fornecidos abaixo; use o exemplo que
# atende ao seu caso de uso de autenticação.

# Configurar autorização via chave de API: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# Descomente abaixo para configurar o prefixo (ex.: Bearer) para a chave de API, se necessário
# configuration.api_key_prefix['api_key'] = 'Bearer'

# Entre em um contexto com uma instância do cliente da API
with client.ApiClient(configuration) as api_client:
    # Crie uma instância da classe da API
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    event = client.WebhookEventName() # WebhookEventName |  (opcional)
    limit = 3.4 # float |  (opcional)

    try:
        api_response = api_instance.get_webhook_sample_payloads(tenant_id, GetWebhookSamplePayloadsOptions(event=event, limit=limit))
        print("The response of DefaultApi->get_webhook_sample_payloads:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->get_webhook_sample_payloads: %s\n" % e)
[inline-code-end]