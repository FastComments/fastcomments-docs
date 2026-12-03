## 매개변수

| 이름 | 타입 | 위치 | 필수 | 설명 |
|------|------|----------|----------|-------------|
| tenantId | string | path | 예 |  |
| urlId | string | query | 예 |  |
| sso | string | query | 아니요 |  |
| includeUserInfo | string | query | 아니요 | 설정하면 각 react id에 대한 사용자 정보(아바타 및 사용자 이름)를 반환합니다. "public"만 허용되며, 이 경우 비공개 프로필은 제외됩니다. |

## 응답

반환값: [`GetV2PageReacts`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_v2_page_reacts.rb)

## 예제

[inline-code-attrs-start title = 'get_v2_page_reacts 예제'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'

api_instance = FastCommentsClient::PublicApi.new
tenant_id = 'tenant_id_example' # String | 
url_id = 'url_id_example' # String | 
opts = {
  sso: 'sso_example', # String | 
  include_user_info: FastCommentsClient::PageReactIncludeUserInfo::PUBLIC # PageReactIncludeUserInfo | 설정하면 각 react id에 대한 사용자 정보(아바타 및 사용자 이름)를 반환합니다. \"public\"만 허용되며, 이 경우 비공개 프로필은 제외됩니다.
}

begin
  
  result = api_instance.get_v2_page_reacts(tenant_id, url_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling PublicApi->get_v2_page_reacts: #{e}"
end
[inline-code-end]