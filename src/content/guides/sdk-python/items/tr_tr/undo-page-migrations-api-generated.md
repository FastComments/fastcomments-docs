Tek bir migrate-pages işindeki her geçişi, en yeniden başlayarak tersine çeviren bir toplu iş kuyruğa alır. 90 gün boyunca kullanılabilir.
Geçişten sonra değişen kayıtlara dokunulmaz, böylece sonraki bir düzenleme asla üzerine yazılmaz.
Geri yüklenen/atlanan sayımlar için GET /api/v1/batch-jobs/{batchJobId} uç noktasını sorgulayın.

## Parametreler

| Ad | Tür | Konum | Zorunlu | Açıklama |
|------|------|----------|----------|-------------|
| tenantId | string | query | Evet |  |
| undoId | string | path | Evet |  |

## Yanıt

Döndürür: [`QueuePageMigrationJobAPIResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/queue_page_migration_job_api_response.py)

## Örnek

[inline-code-attrs-start title = 'undo_page_migrations Örneği'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.models.queue_page_migration_job_api_response import QueuePageMigrationJobAPIResponse
from client.rest import ApiException
from pprint import pprint

# Host tanımlamak isteğe bağlıdır ve varsayılan olarak https://fastcomments.com kullanır
# Desteklenen tüm yapılandırma parametrelerinin listesi için configuration.py dosyasına bakın.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# İstemci, kimlik doğrulama ve yetkilendirme parametrelerini
# API sunucusunun güvenlik politikasına uygun şekilde yapılandırmalıdır.
# Her kimlik doğrulama yöntemi için örnekler aşağıda verilmiştir; kimlik doğrulama
# kullanım senaryonuza uygun örneği kullanın.

# API anahtar yetkilendirmesini yapılandırın: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# Gerekirse API anahtarı için önek (örn. Bearer) ayarlamak üzere aşağıdakinin yorumunu kaldırın
# configuration.api_key_prefix['api_key'] = 'Bearer'

# API istemcisinin bir örneğiyle bir bağlam girin
with client.ApiClient(configuration) as api_client:
    # API sınıfının bir örneğini oluşturun
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    undo_id = 'undo_id_example' # str | 

    try:
        api_response = api_instance.undo_page_migrations(tenant_id, undo_id)
        print("DefaultApi->undo_page_migrations yanıtı:\n")
        pprint(api_response)
    except Exception as e:
        print("DefaultApi->undo_page_migrations çağrılırken istisna oluştu: %s\n" % e)
[inline-code-end]