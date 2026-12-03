## Parametreler

| Ad | Tür | Konum | Zorunlu | Açıklama |
|------|------|----------|----------|-------------|
| tenantId | string | path | Evet |  |
| urlId | string | query | Evet |  |
| sso | string | query | Hayır |  |
| includeUserInfo | string | query | Hayır | Ayarlandığında, her react id için kullanıcıları döndürür (avatarlar ve kullanıcı adları). Yalnızca "public" kabul edilir; bu, özel profilleri hariç tutar. |

## Yanıt

Döndürür: [`GetV2PageReacts`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_v2_page_reacts.py)

## Örnek

[inline-code-attrs-start title = 'get_v2_page_reacts Örneği'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.api.public_api import GetV2PageReactsOptions
from client.models.get_v2_page_reacts import GetV2PageReacts
from client.models.page_react_include_user_info import PageReactIncludeUserInfo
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
    url_id = 'url_id_example' # str | 
    sso = 'sso_example' # str |  (isteğe bağlı)
    include_user_info = client.PageReactIncludeUserInfo() # PageReactIncludeUserInfo | Ayarlandığında, her react id için kullanıcıları döndürür (avatarlar ve kullanıcı adları). Yalnızca \"public\" kabul edilir; bu, özel profilleri hariç tutar. (isteğe bağlı)

    try:
        api_response = api_instance.get_v2_page_reacts(tenant_id, url_id, GetV2PageReactsOptions(sso=sso, include_user_info=include_user_info))
        print("PublicApi->get_v2_page_reacts yanıtı:\n")
        pprint(api_response)
    except Exception as e:
        print("PublicApi->get_v2_page_reacts çağrılırken istisna oluştu: %s\n" % e)
[inline-code-end]