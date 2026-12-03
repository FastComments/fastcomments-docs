谁投票给了哪个选项。匿名投票从不返回投票者，仅限管理员的投票只对管理员或版主返回结果。

## 参数

| 名称 | 类型 | 位置 | 必填 | 描述 |
|------|------|----------|----------|-------------|
| tenantId | string | path | 是 |  |
| commentId | string | path | 是 |  |
| urlId | string | query | 否 |  |
| page | integer | query | 否 |  |
| search | string | query | 否 |  |
| sso | string | query | 否 |  |

## 响应

返回：[`GetPollVoterNamesSuccessResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_poll_voter_names_success_response.rb)

## 示例

[inline-code-attrs-start title = 'get_poll_voters 示例'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'

api_instance = FastCommentsClient::PublicApi.new
tenant_id = 'tenant_id_example' # String | 
comment_id = 'comment_id_example' # String | 
opts = {
  url_id: 'url_id_example', # String | 
  page: 56, # Integer | 
  search: 'search_example', # String | 
  sso: 'sso_example' # String | 
}

begin
  
  result = api_instance.get_poll_voters(tenant_id, comment_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling PublicApi->get_poll_voters: #{e}"
end
[inline-code-end]