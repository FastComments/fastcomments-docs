페이지의 좋아요 수, 선택적으로 좋아요를 누른 사용자를 포함합니다.

## 매개변수

| 이름 | 타입 | 위치 | 필수 | 설명 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 예 |  |
| urlId | string | query | 예 |  |
| includeUserInfo | string | query | 아니요 | "public"은 비공개 프로필 사용자를 생략하고, "include-private"은 포함합니다. |

## 응답

반환값: [`GetPageLikesAPIResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_page_likes_api_response.py)

## 예제

[inline-code-attrs-start title = 'get_page_likes 예제'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.models.get_page_likes_api_response import GetPageLikesAPIResponse
from client.models.page_react_include_user_info import PageReactIncludeUserInfo
from client.rest import ApiException
from pprint import pprint

# 호스트를 정의하는 것은 선택 사항이며 기본값은 https://fastcomments.com입니다
# 지원되는 모든 구성 매개변수 목록은 configuration.py를 참조하세요.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# 클라이언트는 API 서버 보안 정책에 따라
# 인증 및 권한 부여 매개변수를 구성해야 합니다.
# 각 인증 방법에 대한 예제가 아래에 제공되어 있으니, 사용 사례에
# 맞는 예제를 사용하세요.

# API 키 인증 구성: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# 필요한 경우 API 키에 접두사(예: Bearer)를 설정하려면 아래 주석을 해제하세요
# configuration.api_key_prefix['api_key'] = 'Bearer'

# API 클라이언트 인스턴스가 있는 컨텍스트에 진입
with client.ApiClient(configuration) as api_client:
    # API 클래스의 인스턴스 생성
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    url_id = 'url_id_example' # str | 
    include_user_info = client.PageReactIncludeUserInfo() # PageReactIncludeUserInfo | \"public\"은 비공개 프로필 사용자를 생략하고, \"include-private\"은 포함합니다. (optional)

    try:
        api_response = api_instance.get_page_likes(tenant_id, url_id, include_user_info=include_user_info)
        print("The response of DefaultApi->get_page_likes:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->get_page_likes: %s\n" % e)
[inline-code-end]