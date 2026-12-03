テナントのバッチジョブ(インポート、エクスポート、ページ移行など)を新しい順に返します。

## パラメーター

| 名前 | 型 | 場所 | 必須 | 説明 |
|------|------|----------|----------|-------------|
| tenantId | string | query | はい |  |
| type | string | query | いいえ | このタイプのジョブのみ。例: migrate-pages。 |
| status | string | query | いいえ | このステータスのジョブのみ: requested、running、success、failed。 |
| skip | integer | query | いいえ | ページングのためにスキップするジョブ数。 |

## レスポンス

戻り値: [`GetBatchJobsAPIResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_batch_jobs_api_response.rb)

## 例

[inline-code-attrs-start title = 'get_batch_jobs の例'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# 認証のセットアップ
FastCommentsClient.configure do |config|
  # APIキー認証の設定: api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # APIキーにプレフィックスを設定する場合は以下の行のコメントを解除してください。例: 'Bearer' (デフォルトは nil)
  # config.api_key_prefix['x-api-key'] = 'Bearer'
end

api_instance = FastCommentsClient::DefaultApi.new
tenant_id = 'tenant_id_example' # String | 
opts = {
  type: 'type_example', # String | このタイプのジョブのみ。例: migrate-pages。
  status: 'status_example', # String | このステータスのジョブのみ: requested、running、success、failed。
  skip: 56 # Integer | ページングのためにスキップするジョブ数。
}

begin
  
  result = api_instance.get_batch_jobs(tenant_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->get_batch_jobs: #{e}"
end
[inline-code-end]