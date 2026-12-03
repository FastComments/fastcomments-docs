Kiracının (tenant) için yapılandırılmış webhooks'u listeler; hem panodan yönetilen satırlar hem de API abonelikleri dahil.

## Parametreler

| Ad | Tür | Konum | Zorunlu | Açıklama |
|------|------|----------|----------|-------------|
| tenantId | string | query | Evet |  |
| event | string | query | Hayır |  |
| domain | string | query | Hayır |  |
| source | string | query | Hayır |  |
| skip | number | query | Hayır |  |

## Yanıt

Döndürür: [`GetWebhooksResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_webhooks_response.py)

## Örnek

[inline-code-attrs-start title = 'get_webhooks Örneği'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.api.default_api import GetWebhooksOptions
from client.models.get_webhooks_response import GetWebhooksResponse
from client.models.webhook_event_name import WebhookEventName
from client.models.webhook_source import WebhookSource
from client.rest import ApiException
from pprint import pprint

# Host tanımlamak isteğe bağlıdır ve varsayılan olarak https://fastcomments.com kullanılır
# Desteklenen tüm yapılandırma parametrelerinin listesi için configuration.py dosyasına bakın.
configuration = client.Configuration(
    host = "https://fastcomments.com"

)

# İstemcinin, API sunucusunun güvenlik politikasına uygun olarak
# kimlik doğrulama ve yetkilendirme parametrelerini yapılandırması gerekir.
# Her kimlik doğrulama yöntemi için örnekler aşağıda verilmiştir; kullanım
# senaryonuza uygun olan örneği kullanın.

# API anahtar yetkilendirmesini yapılandır: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# Gerekirse API anahtarı için önek (örn. Bearer) ayarlamak üzere aşağıdakinin yorumunu kaldırın
# configuration.api_key_prefix['api_key'] = 'Bearer'

# API istemcisinin bir örneğiyle bir bağlam girin
with client.ApiClient(configuration) as api_client:
    # API sınıfının bir örneğini oluşturun
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    event = client.WebhookEventName() # WebhookEventName |  (isteğe bağlı)
    domain = 'domain_example' # str |  (isteğe bağlı)
    source = client.WebhookSource() # WebhookSource |  (isteğe bağlı)
    skip = 3.4 # float |  (isteğe bağlı)

    try:
        api_response = api_instance.get_webhooks(tenant_id, GetWebhooksOptions(event=event, domain=domain, source=source, skip=skip))
        print("DefaultApi->get_webhooks yanıtı:\n")
        pprint(api_response)
    except Exception as e:
        print("DefaultApi->get_webhooks çağrılırken istisna oluştu: %s\n" % e)
[inline-code-end]