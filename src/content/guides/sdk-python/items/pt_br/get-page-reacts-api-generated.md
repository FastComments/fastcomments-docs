Contagens de reações personalizadas para uma página, opcionalmente com os usuários que reagiram.

## Parâmetros

| Nome | Tipo | Local | Obrigatório | Descrição |
|------|------|----------|----------|-------------|
| tenantId | string | query | Sim |  |
| urlId | string | query | Sim |  |
| includeUserInfo | string | query | Não | "public" omite usuários com perfis privados, "include-private" os inclui. |

## Resposta

Retorna: [`GetPageReactsAPIResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_page_reacts_api_response.py)

## Exemplo

[inline-code-attrs-start title = 'Exemplo de get_page_reacts'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.models.get_page_reacts_api_response import GetPageReactsAPIResponse
from client.models.page_react_include_user_info import PageReactIncludeUserInfo
from client.rest import ApiException
from pprint import pprint

# Definir o host é opcional e o padrão é https://fastcomments.com
# Consulte configuration.py para obter a lista de todos os parâmetros de configuração suportados.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# O cliente deve configurar os parâmetros de autenticação e autorização
# de acordo com a política de segurança do servidor da API.
# Exemplos para cada método de autenticação são fornecidos abaixo, use o exemplo que
# atende ao seu caso de uso de autenticação.

# Configurar autorização por chave de API: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# Descomente abaixo para configurar o prefixo (ex.: Bearer) para a chave de API, se necessário
# configuration.api_key_prefix['api_key'] = 'Bearer'

# Use um contexto com uma instância do cliente da API
with client.ApiClient(configuration) as api_client:
    # Crie uma instância da classe da API
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    url_id = 'url_id_example' # str | 
    include_user_info = client.PageReactIncludeUserInfo() # PageReactIncludeUserInfo | \"public\" omite usuários com perfis privados, \"include-private\" os inclui. (opcional)

    try:
        api_response = api_instance.get_page_reacts(tenant_id, url_id, include_user_info=include_user_info)
        print("The response of DefaultApi->get_page_reacts:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->get_page_reacts: %s\n" % e)
[inline-code-end]