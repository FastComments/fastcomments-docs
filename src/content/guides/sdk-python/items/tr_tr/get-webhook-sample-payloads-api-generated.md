Webhook teslimatlarının kullandığı tam biçimde son yorumlar; entegrasyonlar oluşturmak için (örneğin Zapier
örnek verisi). Her olay aynı yorum nesnesini teslim eder, bu nedenle `event` yalnızca geçerli olmak zorundadır.

## Parametreler

| Ad | Tür | Konum | Zorunlu | Açıklama |
|------|------|----------|----------|-------------|
| tenantId | string | query | Evet |  |
| event | string | query | Hayır |  |
| limit | number | query | Hayır |  |

## Yanıt

Döndürür: [`GetWebhookSamplePayloadsResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_webhook_sample_payloads_response.py)

## Örnek

[inline-code-attrs-start title = 'get_webhook_sample_payloads Örneği'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.api.default_api import GetWebhookSamplePayloadsOptions
from client.models.get_webhook_sample_payloads_response import GetWebhookSamplePayloadsResponse
from client.models.webhook_event_name import WebhookEventName
from client.rest import ApiException
from pprint import pprint

# Host tanımlamak isteğe bağlıdır ve varsayılan olarak https://fastcomments.com kullanılır
# Desteklenen tüm yapılandırma parametrelerinin listesi için configuration.py dosyasına bakın.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# İstemci, kimlik doğrulama ve yetkilendirme parametrelerini
# API sunucusunun güvenlik politikasına uygun şekilde yapılandırmalıdır.
# Her kimlik doğrulama yöntemi için örnekler aşağıda verilmiştir, kimlik doğrulama
# kullanım senaryonuza uygun olan örneği kullanın.

# API key yetkilendirmesini yapılandırın: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# Gerekirse API key için önek (örn. Bearer) ayarlamak üzere aşağıdakinin yorumunu kaldırın
# configuration.api_key_prefix['api_key'] = 'Bearer'

# API client örneğiyle bir bağlam girin
with client.ApiClient(configuration) as api_client:
    # API sınıfının bir örneğini oluşturun
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    event = client.WebhookEventName() # WebhookEventName |  (isteğe bağlı)
    limit = 3.4 # float |  (isteğe bağlı)

    try:
        api_response = api_instance.get_webhook_sample_payloads(tenant_id, GetWebhookSamplePayloadsOptions(event=event, limit=limit))
        print("DefaultApi->get_webhook_sample_payloads yanıtı:\n")
        pprint(api_response)
    except Exception as e:
        print("DefaultApi->get_webhook_sample_payloads çağrılırken istisna oluştu: %s\n" % e)
[inline-code-end]