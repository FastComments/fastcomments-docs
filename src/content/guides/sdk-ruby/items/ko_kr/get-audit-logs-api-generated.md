## 매개변수

| 이름 | 타입 | 위치 | 필수 | 설명 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 예 | 감사 로그를 읽어올 테넌트입니다. |
| limit | integer | query | 아니오 | 반환할 로그 수입니다. 최대 10000, 기본값은 1000입니다. |
| skip | integer | query | 아니오 | 페이징을 위해 건너뛸 로그 수입니다. |
| order | string | query | 아니오 | 이벤트 시간 기준 정렬 방향입니다. 기본값은 DESC(최신순)입니다. |
| after | integer | query | 아니오 |  |
| before | integer | query | 아니오 |  |
| username | string | query | 아니오 | 이 사용자 이름으로 수행된 이벤트만 반환합니다. |
| ip | string | query | 아니오 | 이 IP 주소에서 발생한 이벤트만 반환합니다. |
| crudType | string | query | 아니오 | 이 유형의 이벤트만 반환합니다: c, r, u, d 또는 login. |
| resourceName | string | query | 아니오 | 이 리소스에 대한 이벤트만 반환합니다. 예: User 또는 Moderator. |
| targetId | string | query | 아니오 | 영향을 받은 객체가 이 id를 가진 이벤트만 반환합니다. |
| target | string | query | 아니오 | 영향을 받은 객체의 라벨(예: 사용자 이름 또는 이메일)에 대해 대소문자를 구분하지 않는 부분 문자열 일치입니다. |
| includeManagedTenants | boolean | query | 아니오 | 이 테넌트가 관리하는 테넌트의 이벤트도 반환합니다. |

## 응답

반환값: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_audit_logs_response.rb)

## 예제

[inline-code-attrs-start title = 'get_audit_logs 예제'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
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
tenant_id = 'tenant_id_example' # String | 감사 로그를 읽어올 테넌트입니다.
opts = {
  limit: 56, # Integer | 반환할 로그 수입니다. 최대 10000, 기본값은 1000입니다.
  skip: 56, # Integer | 페이징을 위해 건너뛸 로그 수입니다.
  order: FastCommentsClient::SORTDIR::ASC, # SORTDIR | 이벤트 시간 기준 정렬 방향입니다. 기본값은 DESC(최신순)입니다.
  after: 789, # Integer | 
  before: 789, # Integer | 
  username: 'username_example', # String | 이 사용자 이름으로 수행된 이벤트만 반환합니다.
  ip: 'ip_example', # String | 이 IP 주소에서 발생한 이벤트만 반환합니다.
  crud_type: 'crud_type_example', # String | 이 유형의 이벤트만 반환합니다: c, r, u, d 또는 login.
  resource_name: 'resource_name_example', # String | 이 리소스에 대한 이벤트만 반환합니다. 예: User 또는 Moderator.
  target_id: 'target_id_example', # String | 영향을 받은 객체가 이 id를 가진 이벤트만 반환합니다.
  target: 'target_example', # String | 영향을 받은 객체의 라벨(예: 사용자 이름 또는 이메일)에 대해 대소문자를 구분하지 않는 부분 문자열 일치입니다.
  include_managed_tenants: true # Boolean | 이 테넌트가 관리하는 테넌트의 이벤트도 반환합니다.
}

begin
  
  result = api_instance.get_audit_logs(tenant_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->get_audit_logs: #{e}"
end
[inline-code-end]