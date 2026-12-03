테넌트의 배치 작업(가져오기, 내보내기, 페이지 마이그레이션 등), 최신 항목부터 순서대로 표시합니다.

## 매개변수

| 이름 | 타입 | 위치 | 필수 | 설명 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 예 |  |
| type | string | query | 아니요 | 이 타입의 작업만 조회합니다. 예: migrate-pages. |
| status | string | query | 아니요 | 이 상태의 작업만 조회합니다: requested, running, success 또는 failed. |
| skip | integer | query | 아니요 | 페이징을 위해 건너뛸 작업 수입니다. |

## 응답

반환값: [`GetBatchJobsAPIResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_batch_jobs_api_response.rb)

## 예제

[inline-code-attrs-start title = 'get_batch_jobs 예제'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# setup authorization
FastCommentsClient.configure do |config|
  # Configure API key authorization: api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # Uncomment the following line to set a prefix for the API key, e.g. 'Bearer' (defaults to nil)
  # config.api_key_prefix['x-api-key'] = 'Bearer'
end

api_instance = FastCommentsClient::DefaultApi.new
tenant_id = 'tenant_id_example' # String | 
opts = {
  type: 'type_example', # String | 이 타입의 작업만 조회합니다. 예: migrate-pages.
  status: 'status_example', # String | 이 상태의 작업만 조회합니다: requested, running, success 또는 failed.
  skip: 56 # Integer | 페이징을 위해 건너뛸 작업 수입니다.
}

begin
  
  result = api_instance.get_batch_jobs(tenant_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->get_batch_jobs: #{e}"
end
[inline-code-end]