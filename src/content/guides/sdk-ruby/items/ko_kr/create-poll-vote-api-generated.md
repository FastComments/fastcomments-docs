투표(poll)에 표를 기록하거나, 기존 표를 다른 선택지로 이동합니다. 투표자는 투표당 최대 하나의 표를 가질 수 있으므로, 동일한 투표자에 대해 이 작업을 다시 호출하면 표가 추가되는 것이 아니라 이동됩니다.

이 작업은 사이트의 투표 설정을 따릅니다: 투표가 로그인 사용자로 제한된 경우 anonUserId만 있는 표는 거부되며, 익명 투표는 IP별 투표당 속도 제한이 적용됩니다.

## 매개변수

| 이름 | 타입 | 위치 | 필수 | 설명 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 예 |  |

## 응답

반환값: [`CreatePollVoteResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/create_poll_vote_response.rb)

## 예제

[inline-code-attrs-start title = 'create_poll_vote 예제'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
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
create_poll_vote_body = FastCommentsClient::CreatePollVoteBody.new({comment_id: 'comment_id_example', option_id: 'option_id_example'}) # CreatePollVoteBody | 

begin
  
  result = api_instance.create_poll_vote(tenant_id, create_poll_vote_body)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->create_poll_vote: #{e}"
end
[inline-code-end]