配信停止(REST hookのunsubscribe)。このAPIを通じて作成されたサブスクリプションのみがここで削除できます。ダッシュボードで管理されているwebhookは、ダッシュボード上で編集してください。

## パラメータ

| 名前 | 型 | 場所 | 必須 | 説明 |
|------|------|----------|----------|-------------|
| tenantId | string | query | はい |  |
| id | string | path | はい |  |

## レスポンス

戻り値: [`APIEmptyResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/api_empty_response.py)

## 例

[inline-code-attrs-start title = 'delete_webhook の例'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.models.api_empty_response import APIEmptyResponse
from client.rest import ApiException
from pprint import pprint

# ホストの定義は任意で、デフォルトは https://fastcomments.com です
# サポートされている設定パラメータの一覧は configuration.py を参照してください。
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# クライアントはAPIサーバーのセキュリティポリシーに従って
# 認証および認可パラメータを設定する必要があります。
# 各認証方式の例を以下に示します。ご自身のユースケースに合う例を
# 使用してください。

# APIキー認証(api_key)を設定
configuration.api_key['api_key'] = os.environ["API_KEY"]

# 必要に応じて、APIキーのプレフィックス(例: Bearer)を設定する場合は以下のコメントを解除
# configuration.api_key_prefix['api_key'] = 'Bearer'

# APIクライアントのインスタンスを含むコンテキストに入る
with client.ApiClient(configuration) as api_client:
    # APIクラスのインスタンスを作成
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    id = 'id_example' # str | 

    try:
        api_response = api_instance.delete_webhook(tenant_id, id)
        print("The response of DefaultApi->delete_webhook:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->delete_webhook: %s\n" % e)
[inline-code-end]