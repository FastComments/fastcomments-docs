하나의 배치 작업에 대한 상태, 진행 상황 및 완료된 경우의 결과입니다.

## 매개변수

| 이름 | 타입 | 위치 | 필수 | 설명 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 예 |  |
| id | string | path | 예 |  |

## 응답

반환값: [`GetBatchJobAPIResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_batch_job_api_response.rb)

## 예제

[inline-code-attrs-start title = 'get_batch_job 예제'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# authorization 설정
FastCommentsClient.configure do |config|
  # API key authorization 설정: api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # API key에 prefix를 설정하려면 다음 줄의 주석을 해제하세요, 예: 'Bearer' (기본값은 nil)
  # config.api_key_prefix['x-api-key'] = 'Bearer'
end

api_instance = FastCommentsClient::DefaultApi.new
tenant_id = 'tenant_id_example' # String | 
id = 'id_example' # String | 

begin
  
  result = api_instance.get_batch_job(tenant_id, id)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->get_batch_job: #{e}"
end
[inline-code-end]