テナントのバッチジョブ(インポート、エクスポート、ページ移行など)を新しい順に返します。

## パラメーター

| 名前 | 型 | 場所 | 必須 | 説明 |
|------|------|----------|----------|-------------|
| tenantId | string | query | はい |  |
| type | string | query | いいえ | このタイプのジョブのみ。例: migrate-pages。 |
| status | string | query | いいえ | このステータスのジョブのみ: requested、running、success、failed。 |
| skip | integer | query | いいえ | ページングのためにスキップするジョブ数。 |

## レスポンス

戻り値: [`GetBatchJobsAPIResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_batch_jobs_api_response.py)

## 例

[inline-code-attrs-start title = 'get_batch_jobs の例'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.api.default_api import GetBatchJobsOptions
from client.models.get_batch_jobs_api_response import GetBatchJobsAPIResponse
from client.rest import ApiException
from pprint import pprint

# ホストの定義は任意で、デフォルトは https://fastcomments.com です
# サポートされているすべての設定パラメーターの一覧は configuration.py を参照してください。
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# クライアントは、APIサーバーのセキュリティポリシーに従って
# 認証および認可パラメーターを設定する必要があります。
# 各認証方法の例を以下に示します。認証のユースケースに
# 合った例を使用してください。

# APIキー認証の設定: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# 必要に応じて、APIキーのプレフィックス(例: Bearer)を設定するには以下のコメントを解除してください
# configuration.api_key_prefix['api_key'] = 'Bearer'

# APIクライアントのインスタンスを使用してコンテキストに入る
with client.ApiClient(configuration) as api_client:
    # APIクラスのインスタンスを作成する
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    type = 'type_example' # str | このタイプのジョブのみ。例: migrate-pages。 (optional)
    status = 'status_example' # str | このステータスのジョブのみ: requested、running、success、failed。 (optional)
    skip = 56 # int | ページングのためにスキップするジョブ数。 (optional)

    try:
        api_response = api_instance.get_batch_jobs(tenant_id, GetBatchJobsOptions(type=type, status=status, skip=skip))
        print("The response of DefaultApi->get_batch_jobs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->get_batch_jobs: %s\n" % e)
[inline-code-end]