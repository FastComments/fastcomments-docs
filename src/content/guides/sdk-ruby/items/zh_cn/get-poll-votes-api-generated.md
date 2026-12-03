单个投票背后的具体投票记录，按时间从旧到新排列。

投票属于某条评论，因此投票记录总是按单个投票读取 - 必须提供 commentId。这确保每个查询都能命中该集合已有的索引。

遵循投票的隐私设置：匿名投票的投票记录无法读取（poll-anonymous），无论是通过此接口还是通过 id。

## 参数

| 名称 | 类型 | 位置 | 必填 | 描述 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 是 |  |
| commentId | string | query | 是 |  |
| voterId | string | query | 否 |  |
| optionId | string | query | 否 |  |
| skip | integer | query | 否 |  |

## 响应

返回：[`GetPollVotesResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_poll_votes_response.rb)

## 示例

[inline-code-attrs-start title = 'get_poll_votes 示例'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# 设置授权
FastCommentsClient.configure do |config|
  # 配置 API 密钥授权：api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # 如需为 API 密钥设置前缀（例如 'Bearer'），请取消下面这行的注释（默认为 nil）
  # config.api_key_prefix['x-api-key'] = 'Bearer'
end

api_instance = FastCommentsClient::DefaultApi.new
tenant_id = 'tenant_id_example' # String | 
comment_id = 'comment_id_example' # String | 
opts = {
  voter_id: 'voter_id_example', # String | 
  option_id: 'option_id_example', # String | 
  skip: 56 # Integer | 
}

begin
  
  result = api_instance.get_poll_votes(tenant_id, comment_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->get_poll_votes: #{e}"
end
[inline-code-end]