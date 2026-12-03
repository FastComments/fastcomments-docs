Kiracının toplu işleri (içe aktarmalar, dışa aktarmalar, sayfa geçişleri...), en yeniden eskiye doğru sıralı.

## Parametreler

| Ad | Tür | Konum | Zorunlu | Açıklama |
|------|------|----------|----------|-------------|
| tenantId | string | query | Evet |  |
| type | string | query | Hayır | Yalnızca bu türdeki işler, örneğin migrate-pages. |
| status | string | query | Hayır | Yalnızca bu durumda olan işler: requested, running, success veya failed. |
| skip | integer | query | Hayır | Sayfalama için kaç işin atlanacağı. |

## Yanıt

Döndürür: [`GetBatchJobsAPIResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_batch_jobs_api_response.py)

## Örnek

[inline-code-attrs-start title = 'get_batch_jobs Örneği'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.api.default_api import GetBatchJobsOptions
from client.models.get_batch_jobs_api_response import GetBatchJobsAPIResponse
from client.rest import ApiException
from pprint import pprint

# Host tanımlamak isteğe bağlıdır ve varsayılan olarak https://fastcomments.com kullanılır
# Desteklenen tüm yapılandırma parametrelerinin listesi için configuration.py dosyasına bakın.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# İstemci, kimlik doğrulama ve yetkilendirme parametrelerini
# API sunucusunun güvenlik politikasına uygun şekilde yapılandırmalıdır.
# Her kimlik doğrulama yöntemi için örnekler aşağıda verilmiştir; kimlik doğrulama
# kullanım durumunuza uygun olan örneği kullanın.

# API anahtar yetkilendirmesini yapılandır: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# Gerekirse API anahtarı için önek (örn. Bearer) ayarlamak üzere aşağıdaki satırın yorumunu kaldırın
# configuration.api_key_prefix['api_key'] = 'Bearer'

# API istemcisinin bir örneğiyle bir bağlam girin
with client.ApiClient(configuration) as api_client:
    # API sınıfının bir örneğini oluşturun
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    type = 'type_example' # str | Yalnızca bu türdeki işler, örneğin migrate-pages. (isteğe bağlı)
    status = 'status_example' # str | Yalnızca bu durumda olan işler: requested, running, success veya failed. (isteğe bağlı)
    skip = 56 # int | Sayfalama için kaç işin atlanacağı. (isteğe bağlı)

    try:
        api_response = api_instance.get_batch_jobs(tenant_id, GetBatchJobsOptions(type=type, status=status, skip=skip))
        print("The response of DefaultApi->get_batch_jobs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->get_batch_jobs: %s\n" % e)
[inline-code-end]