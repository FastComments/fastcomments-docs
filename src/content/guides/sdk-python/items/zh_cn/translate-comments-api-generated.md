将给定的评论翻译为组件的语言环境。仅当匹配的组件自定义规则的“评论翻译”设置为“自动”或“手动”时可用。

## 参数

| 名称 | 类型 | 位置 | 必填 | 描述 |
|------|------|----------|----------|-------------|
| tenantId | string | path | 是 |  |
| urlId | string | query | 是 |  |
| sso | string | query | 否 |  |
| locale | string | query | 否 |  |

## 响应

返回：[`CommentTranslationsResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/comment_translations_response.py)

## 示例

[inline-code-attrs-start title = 'translate_comments 示例'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.api.public_api import TranslateCommentsOptions
from client.models.comment_translations_request import CommentTranslationsRequest
from client.models.comment_translations_response import CommentTranslationsResponse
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
    comment_translations_request = client.CommentTranslationsRequest() # CommentTranslationsRequest | 
    sso = 'sso_example' # str |  (optional)
    locale = 'locale_example' # str |  (optional)

    try:
        api_response = api_instance.translate_comments(tenant_id, url_id, comment_translations_request, TranslateCommentsOptions(sso=sso, locale=locale))
        print("The response of PublicApi->translate_comments:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PublicApi->translate_comments: %s\n" % e)
[inline-code-end]