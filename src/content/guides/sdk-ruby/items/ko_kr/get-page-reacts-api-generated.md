페이지에 대한 사용자 지정 리액트 카운트, 선택적으로 리액트한 사용자 정보 포함.

## 매개변수

| 이름 | 타입 | 위치 | 필수 | 설명 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 예 |  |
| urlId | string | query | 예 |  |
| includeUserInfo | string | query | 아니요 | "public"은 비공개 프로필 사용자를 생략하고, "include-private"은 포함합니다. |

## 응답

반환값: [`GetPageReactsAPIResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_page_reacts_api_response.rb)

## 예제

[inline-code-attrs-start title = 'get_page_reacts 예제'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# 인증 설정
FastCommentsClient.configure do |config|
  # API 키 인증 설정: api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # API 키에 접두사를 설정하려면 다음 줄의 주석을 해제하세요. 예: 'Bearer' (기본값은 nil)
  # config.api_key_prefix['x-api-key'] = 'Bearer'
end

api_instance = FastCommentsClient::DefaultApi.new
tenant_id = 'tenant_id_example' # String | 
url_id = 'url_id_example' # String | 
opts = {
  include_user_info: FastCommentsClient::PageReactIncludeUserInfo::PUBLIC # PageReactIncludeUserInfo | \"public\"은 비공개 프로필 사용자를 생략하고, \"include-private\"은 포함합니다.
}

begin
  
  result = api_instance.get_page_reacts(tenant_id, url_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->get_page_reacts: #{e}"
end
[inline-code-end]