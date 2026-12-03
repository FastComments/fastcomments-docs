1つの migrate-pages ジョブからのすべてのマイグレーションを新しいものから順に元に戻すバッチジョブをキューに入れます。90日間利用可能です。
マイグレーション以降に変更されたレコードはそのまま維持されるため、後からの編集が上書きされることはありません。
復元/スキップされた数を確認するには、GET /api/v1/batch-jobs/{batchJobId} をポーリングしてください。

## パラメーター

| 名前 | 型 | 場所 | 必須 | 説明 |
|------|------|----------|----------|-------------|
| tenantId | string | query | はい |  |
| undoId | string | path | はい |  |

## レスポンス

戻り値: [`QueuePageMigrationJobAPIResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/queue_page_migration_job_api_response.rb)

## 例

[inline-code-attrs-start title = 'undo_page_migrations の例'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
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
undo_id = 'undo_id_example' # String | 

begin
  
  result = api_instance.undo_page_migrations(tenant_id, undo_id)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->undo_page_migrations: #{e}"
end
[inline-code-end]