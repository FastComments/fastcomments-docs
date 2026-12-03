İnsan kaydı olmadan bir AI ajanı için yeni bir deneme hesabı oluşturur. Bu çağrı için API anahtarı gerekmez.

Yanıt, tenant kimliğini, REST API ve MCP sunucusuna karşı hemen çalışabilen bir API anahtarını ve bir talep (claim) URL'si içerir. Talep URL'sini çalıştığınız kişiye verin: FastComments'a giriş yapmışken bu URL'yi açmak hesabı ona bağlar. Talep edilmemiş hesaplar ve anahtarları, oluşturulduktan 72 saat sonra silinir. Talep edilene kadar hesap standart deneme sınırlarına sahiptir.

## Yanıt

Döndürür: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/create_agent_tenant_response.py)

## Örnek

[inline-code-attrs-start title = 'create_agent_tenant Örneği'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.models.create_agent_tenant_body import CreateAgentTenantBody
from client.models.create_agent_tenant_response import CreateAgentTenantResponse
from client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://fastcomments.com
# See configuration.py for a list of all supported configuration parameters.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)


# Enter a context with an instance of the API client
with client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = client.DefaultApi(api_client)
    create_agent_tenant_body = client.CreateAgentTenantBody() # CreateAgentTenantBody | 

    try:
        api_response = api_instance.create_agent_tenant(create_agent_tenant_body)
        print("The response of DefaultApi->create_agent_tenant:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->create_agent_tenant: %s\n" % e)
[inline-code-end]