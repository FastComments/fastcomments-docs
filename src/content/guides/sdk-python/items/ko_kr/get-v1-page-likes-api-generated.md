## 매개변수

| 이름 | 타입 | 위치 | 필수 | 설명 |
|------|------|----------|----------|-------------|
| tenantId | string | path | 예 |  |
| urlId | string | query | 예 |  |
| sso | string | query | 아니요 |  |
| includeUserInfo | string | query | 아니요 | 설정하면 페이지를 좋아요한 사용자(아바타 및 사용자 이름)를 반환합니다. "public"만 허용되며, 이는 비공개 프로필을 제외합니다. |

## 응답

반환값: [`GetV1PageLikes`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_v1_page_likes.py)

## 예제

[inline-code-attrs-start title = 'get_v1_page_likes 예제'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.api.public_api import GetV1PageLikesOptions
from client.models.get_v1_page_likes import GetV1PageLikes
from client.models.page_react_include_user_info import PageReactIncludeUserInfo
from client.rest import ApiException
from pprint import pprint

# 호스트 정의는 선택 사항이며 기본값은 https://fastcomments.com입니다
# 지원되는 모든 구성 매개변수 목록은 configuration.py를 참조하세요.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)


# API 클라이언트 인스턴스와 함께 컨텍스트를 입력합니다
with client.ApiClient(configuration) as api_client:
    # API 클래스의 인스턴스를 생성합니다
    api_instance = client.PublicApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    url_id = 'url_id_example' # str | 
    sso = 'sso_example' # str |  (선택 사항)
    include_user_info = client.PageReactIncludeUserInfo() # PageReactIncludeUserInfo | 설정하면 페이지를 좋아요한 사용자(아바타 및 사용자 이름)를 반환합니다. \"public\"만 허용되며, 이는 비공개 프로필을 제외합니다. (선택 사항)

    try:
        api_response = api_instance.get_v1_page_likes(tenant_id, url_id, GetV1PageLikesOptions(sso=sso, include_user_info=include_user_info))
        print("The response of PublicApi->get_v1_page_likes:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PublicApi->get_v1_page_likes: %s\n" % e)
[inline-code-end]