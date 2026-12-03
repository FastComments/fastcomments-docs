## Parametreler

| Ad | Tür | Konum | Zorunlu | Açıklama |
|------|------|----------|----------|-------------|
| tenantId | string | path | Evet |  |
| commentId | string | path | Evet |  |
| urlId | string | query | Hayır |  |
| broadcastId | string | query | Hayır |  |
| sso | string | query | Hayır |  |

## Yanıt

Döndürür: [`VotePollResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/vote_poll_response.py)

## Örnek

[inline-code-attrs-start title = 'vote_poll Örneği'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.api.public_api import VotePollOptions
from client.models.vote_poll_body import VotePollBody
from client.models.vote_poll_response import VotePollResponse
from client.rest import ApiException
from pprint import pprint

# Host tanımlamak isteğe bağlıdır ve varsayılan olarak https://fastcomments.com kullanılır
# Desteklenen tüm yapılandırma parametrelerinin listesi için configuration.py dosyasına bakın.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)


# API istemcisinin bir örneğiyle bir bağlam girin
with client.ApiClient(configuration) as api_client:
    # API sınıfının bir örneğini oluşturun
    api_instance = client.PublicApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    comment_id = 'comment_id_example' # str | 
    vote_poll_body = client.VotePollBody() # VotePollBody | 
    url_id = 'url_id_example' # str |  (isteğe bağlı)
    broadcast_id = 'broadcast_id_example' # str |  (isteğe bağlı)
    sso = 'sso_example' # str |  (isteğe bağlı)

    try:
        api_response = api_instance.vote_poll(tenant_id, comment_id, vote_poll_body, VotePollOptions(url_id=url_id, broadcast_id=broadcast_id, sso=sso))
        print("The response of PublicApi->vote_poll:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PublicApi->vote_poll: %s\n" % e)
[inline-code-end]