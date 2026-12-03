1つのバッチジョブのステータス、進捗状況、および完了後の結果。

## パラメーター

| 名前 | 型 | 場所 | 必須 | 説明 |
|------|------|----------|----------|-------------|
| tenantId | string | query | はい |  |
| id | string | path | はい |  |

## レスポンス

戻り値: [`GetBatchJobAPIResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_batch_job_api_response.py)

## 例

[inline-code-attrs-start title = 'get_batch_job の例'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.models.get_batch_job_api_response import GetBatchJobAPIResponse
from client.rest import ApiException
from pprint import pprint

# ホストの定義は任意で、デフォルトは https://fastcomments.com です
# サポートされているすべての設定パラメーターの一覧は configuration.py を参照してください。
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# クライアントは、APIサーバーのセキュリティポリシーに従って
# 認証および認可パラメーターを設定する必要があります。
# 各認証方式の例を以下に示します。ご自身の認証ユースケースに
# 合う例を使用してください。

# APIキー認証の設定: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# 必要に応じて、APIキーのプレフィックス(例: Bearer)を設定する場合は以下のコメントを解除してください
# configuration.api_key_prefix['api_key'] = 'Bearer'

# APIクライアントのインスタンスを持つコンテキストに入ります
with client.ApiClient(configuration) as api_client:
    # APIクラスのインスタンスを作成します
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    id = 'id_example' # str | 

    try:
        api_response = api_instance.get_batch_job(tenant_id, id)
        print("The response of DefaultApi->get_batch_job:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->get_batch_job: %s\n" % e)
[inline-code-end]