## パラメータ

| 名前 | 型 | 場所 | 必須 | 説明 |
|------|------|----------|----------|-------------|
| tenantId | string | query | はい | 監査ログを読み取る対象のテナント。 |
| limit | integer | query | いいえ | 返すログの件数。最大10000、デフォルトは1000。 |
| skip | integer | query | いいえ | ページングのためにスキップするログの件数。 |
| order | string | query | いいえ | イベント時刻のソート方向。デフォルトはDESC(新しい順)。 |
| after | integer | query | いいえ |  |
| before | integer | query | いいえ |  |
| username | string | query | いいえ | このユーザー名によって実行されたイベントのみ返します。 |
| ip | string | query | いいえ | このIPアドレスからのイベントのみ返します。 |
| crudType | string | query | いいえ | このタイプのイベントのみ返します: c、r、u、d、または login。 |
| resourceName | string | query | いいえ | このリソース(例: User や Moderator)のイベントのみ返します。 |
| targetId | string | query | いいえ | 影響を受けたオブジェクトがこのidを持つイベントのみ返します。 |
| target | string | query | いいえ | 影響を受けたオブジェクトのラベル(例: ユーザー名やメールアドレス)に対する大文字小文字を区別しない部分一致。 |
| includeManagedTenants | boolean | query | いいえ | このテナントが管理するテナントのイベントも返します。 |

## レスポンス

戻り値: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_audit_logs_response.rb)

## 例

[inline-code-attrs-start title = 'get_audit_logs の例'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# 認証のセットアップ
FastCommentsClient.configure do |config|
  # APIキー認証の設定: api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # APIキーにプレフィックスを設定する場合は以下の行のコメントを解除してください。例: 'Bearer' (デフォルトはnil)
  # config.api_key_prefix['x-api-key'] = 'Bearer'
end

api_instance = FastCommentsClient::DefaultApi.new
tenant_id = 'tenant_id_example' # String | 監査ログを読み取る対象のテナント。
opts = {
  limit: 56, # Integer | 返すログの件数。最大10000、デフォルトは1000。
  skip: 56, # Integer | ページングのためにスキップするログの件数。
  order: FastCommentsClient::SORTDIR::ASC, # SORTDIR | イベント時刻のソート方向。デフォルトはDESC(新しい順)。
  after: 789, # Integer | 
  before: 789, # Integer | 
  username: 'username_example', # String | このユーザー名によって実行されたイベントのみ返します。
  ip: 'ip_example', # String | このIPアドレスからのイベントのみ返します。
  crud_type: 'crud_type_example', # String | このタイプのイベントのみ返します: c、r、u、d、または login。
  resource_name: 'resource_name_example', # String | このリソース(例: User や Moderator)のイベントのみ返します。
  target_id: 'target_id_example', # String | 影響を受けたオブジェクトがこのidを持つイベントのみ返します。
  target: 'target_example', # String | 影響を受けたオブジェクトのラベル(例: ユーザー名やメールアドレス)に対する大文字小文字を区別しない部分一致。
  include_managed_tenants: true # Boolean | このテナントが管理するテナントのイベントも返します。
}

begin
  
  result = api_instance.get_audit_logs(tenant_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->get_audit_logs: #{e}"
end
[inline-code-end]