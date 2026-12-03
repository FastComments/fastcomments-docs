## Parametreler

| Ad | Tür | Konum | Zorunlu | Açıklama |
|------|------|----------|----------|-------------|
| tenantId | string | path | Evet |  |
| urlId | string | query | Evet |  |
| sso | string | query | Hayır |  |
| includeUserInfo | string | query | Hayır | Ayarlandığında, sayfayı beğenen kullanıcıları döndürür (avatarlar ve kullanıcı adları). Yalnızca "public" kabul edilir; bu, özel profilleri çıkarır. |

## Yanıt

Döndürür: [`GetV1PageLikes`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_v1_page_likes.py)

## Örnek

[inline-code-attrs-start title = 'get_v1_page_likes Örneği'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.api.public_api import GetV1PageLikesOptions
from client.models.get_v1_page_likes import GetV1PageLikes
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
    include_user_info = client.PageReactIncludeUserInfo() # PageReactIncludeUserInfo | Ayarlandığında, sayfayı beğenen kullanıcıları döndürür (avatarlar ve kullanıcı adları). Yalnızca \"public\" kabul edilir; bu, özel profilleri çıkarır. (isteğe bağlı)

    try:
        api_response = api_instance.get_v1_page_likes(tenant_id, url_id, GetV1PageLikesOptions(sso=sso, include_user_info=include_user_info))
        print("The response of PublicApi->get_v1_page_likes:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PublicApi->get_v1_page_likes: %s\n" % e)
[inline-code-end]