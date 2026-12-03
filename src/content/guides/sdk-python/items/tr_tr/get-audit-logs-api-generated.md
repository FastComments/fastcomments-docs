## Parametreler

| Ad | Tür | Konum | Zorunlu | Açıklama |
|------|------|----------|----------|-------------|
| tenantId | string | query | Evet | Denetim kayıtlarının okunacağı kiracı (tenant). |
| limit | integer | query | Hayır | Kaç kayıt döndürülecek. Maksimum 10000, varsayılan 1000. |
| skip | integer | query | Hayır | Sayfalama için kaç kaydın atlanacağı. |
| order | string | query | Hayır | Olay zamanına göre sıralama yönü. Varsayılan DESC (en yeniden eskiye). |
| after | integer | query | Hayır |  |
| before | integer | query | Hayır |  |
| username | string | query | Hayır | Yalnızca bu kullanıcı adı tarafından gerçekleştirilen olayları döndür. |
| ip | string | query | Hayır | Yalnızca bu IP adresinden gelen olayları döndür. |
| crudType | string | query | Hayır | Yalnızca bu türdeki olayları döndür: c, r, u, d veya login. |
| resourceName | string | query | Hayır | Yalnızca bu kaynakla ilgili olayları döndür, örn. User veya Moderator. |
| targetId | string | query | Hayır | Yalnızca etkilenen nesnesi bu id'ye sahip olan olayları döndür. |
| target | string | query | Hayır | Etkilenen nesnenin etiketinde büyük/küçük harfe duyarsız alt dize eşleşmesi, örn. bir kullanıcı adı veya e-posta. |
| includeManagedTenants | boolean | query | Hayır | Bu kiracının yönettiği kiracılardan gelen olayları da döndür. |

## Yanıt

Döndürür: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_audit_logs_response.py)

## Örnek

[inline-code-attrs-start title = 'get_audit_logs Örneği'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.api.default_api import GetAuditLogsOptions
from client.models.get_audit_logs_response import GetAuditLogsResponse
from client.models.sortdir import SORTDIR
from client.rest import ApiException
from pprint import pprint

# Host tanımlamak isteğe bağlıdır ve varsayılan olarak https://fastcomments.com kullanılır
# Desteklenen tüm yapılandırma parametrelerinin listesi için configuration.py dosyasına bakın.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# İstemci, kimlik doğrulama ve yetkilendirme parametrelerini
# API sunucusunun güvenlik politikasına uygun şekilde yapılandırmalıdır.
# Her kimlik doğrulama yöntemi için örnekler aşağıda verilmiştir; kullanım
# senaryonuza uygun olan örneği kullanın.

# API key yetkilendirmesini yapılandır: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# Gerekirse API key için önek (örn. Bearer) ayarlamak üzere aşağıdakinin yorumunu kaldırın
# configuration.api_key_prefix['api_key'] = 'Bearer'

# API istemcisinin bir örneğiyle bir bağlam girin
with client.ApiClient(configuration) as api_client:
    # API sınıfının bir örneğini oluşturun
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | Denetim kayıtlarının okunacağı kiracı (tenant).
    limit = 56 # int | Kaç kayıt döndürülecek. Maksimum 10000, varsayılan 1000. (optional)
    skip = 56 # int | Sayfalama için kaç kaydın atlanacağı. (optional)
    order = client.SORTDIR() # SORTDIR | Olay zamanına göre sıralama yönü. Varsayılan DESC (en yeniden eskiye). (optional)
    after = 56 # int |  (optional)
    before = 56 # int |  (optional)
    username = 'username_example' # str | Yalnızca bu kullanıcı adı tarafından gerçekleştirilen olayları döndür. (optional)
    ip = 'ip_example' # str | Yalnızca bu IP adresinden gelen olayları döndür. (optional)
    crud_type = 'crud_type_example' # str | Yalnızca bu türdeki olayları döndür: c, r, u, d veya login. (optional)
    resource_name = 'resource_name_example' # str | Yalnızca bu kaynakla ilgili olayları döndür, örn. User veya Moderator. (optional)
    target_id = 'target_id_example' # str | Yalnızca etkilenen nesnesi bu id'ye sahip olan olayları döndür. (optional)
    target = 'target_example' # str | Etkilenen nesnenin etiketinde büyük/küçük harfe duyarsız alt dize eşleşmesi, örn. bir kullanıcı adı veya e-posta. (optional)
    include_managed_tenants = True # bool | Bu kiracının yönettiği kiracılardan gelen olayları da döndür. (optional)

    try:
        api_response = api_instance.get_audit_logs(tenant_id, GetAuditLogsOptions(limit=limit, skip=skip, order=order, after=after, before=before, username=username, ip=ip, crud_type=crud_type, resource_name=resource_name, target_id=target_id, target=target, include_managed_tenants=include_managed_tenants))
        print("The response of DefaultApi->get_audit_logs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->get_audit_logs: %s\n" % e)
[inline-code-end]