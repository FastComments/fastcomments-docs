주어진 댓글들을 위젯 로케일로 번역합니다. 일치하는 위젯 커스터마이즈 규칙의 Comment Translation이 Automatic 또는 Manual로 설정된 경우에만 사용할 수 있습니다.

## 매개변수

| 이름 | 타입 | 위치 | 필수 | 설명 |
|------|------|----------|----------|-------------|
| tenantId | string | path | 예 |  |
| urlId | string | query | 예 |  |
| sso | string | query | 아니요 |  |
| locale | string | query | 아니요 |  |

## 응답

반환값: [`CommentTranslationsResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/comment_translations_response.rb)

## 예제

[inline-code-attrs-start title = 'translate_comments 예제'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'

api_instance = FastCommentsClient::PublicApi.new
tenant_id = 'tenant_id_example' # String | 
url_id = 'url_id_example' # String | 
comment_translations_request = FastCommentsClient::CommentTranslationsRequest.new({comment_ids: ['comment_ids_example']}) # CommentTranslationsRequest | 
opts = {
  sso: 'sso_example', # String | 
  locale: 'locale_example' # String | 
}

begin
  
  result = api_instance.translate_comments(tenant_id, url_id, comment_translations_request, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling PublicApi->translate_comments: #{e}"
end
[inline-code-end]