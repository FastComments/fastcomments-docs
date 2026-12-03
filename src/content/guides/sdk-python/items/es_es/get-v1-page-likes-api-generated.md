## Parámetros

| Nombre | Tipo | Ubicación | Requerido | Descripción |
|------|------|----------|----------|-------------|
| tenantId | string | path | Sí |  |
| urlId | string | query | Sí |  |
| sso | string | query | No |  |
| includeUserInfo | string | query | No | Cuando se establece, devuelve los usuarios que dieron "me gusta" a la página (avatares y nombres de usuario). Solo se acepta "public", que omite los perfiles privados. |

## Respuesta

Devuelve: [`GetV1PageLikes`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_v1_page_likes.py)

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de get_v1_page_likes'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.api.public_api import GetV1PageLikesOptions
from client.models.get_v1_page_likes import GetV1PageLikes
from client.models.page_react_include_user_info import PageReactIncludeUserInfo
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
    api_instance = client.PublicApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    url_id = 'url_id_example' # str | 
    sso = 'sso_example' # str |  (optional)
    include_user_info = client.PageReactIncludeUserInfo() # PageReactIncludeUserInfo | Cuando se establece, devuelve los usuarios que dieron \"me gusta\" a la página (avatares y nombres de usuario). Solo se acepta \"public\", que omite los perfiles privados. (optional)

    try:
        api_response = api_instance.get_v1_page_likes(tenant_id, url_id, GetV1PageLikesOptions(sso=sso, include_user_info=include_user_info))
        print("The response of PublicApi->get_v1_page_likes:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PublicApi->get_v1_page_likes: %s\n" % e)
[inline-code-end]