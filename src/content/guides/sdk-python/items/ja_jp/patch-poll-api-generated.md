投票の集計を保持したまま、その場で投票を編集します: 質問の変更、選択肢のラベル変更、投票の締め切り・再開、投票者を閲覧できる対象の変更などが可能です。選択肢は id で指定されます。選択肢の追加、削除、並べ替えを行うには、リスト全体を PUT してください。

## パラメーター

| 名前 | 型 | 場所 | 必須 | 説明 |
|------|------|----------|----------|-------------|
| tenantId | string | query | はい |  |
| commentId | string | path | はい |  |

## レスポンス

戻り値: [`SavePollResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/save_poll_response.py)

## 例

[inline-code-attrs-start title = 'patch_poll の例'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.models.comment_poll_patch import CommentPollPatch
from client.models.save_poll_response import SavePollResponse
from client.rest import ApiException
from pprint import pprint

# ホストの定義は任意で、デフォルトは https://fastcomments.com です
# サポートされているすべての設定パラメーターの一覧は configuration.py を参照してください。
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# クライアントは、APIサーバーのセキュリティポリシーに従って
# 認証および認可パラメーターを設定する必要があります。
# 各認証方式の例を以下に示します。ご利用の認証ユースケースに
# 合った例を使用してください。

# APIキー認証の設定: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# 必要に応じて、APIキーにプレフィックス(例: Bearer)を設定する場合は以下のコメントを解除してください
# configuration.api_key_prefix['api_key'] = 'Bearer'

# APIクライアントのインスタンスを含むコンテキストに入ります
with client.ApiClient(configuration) as api_client:
    # APIクラスのインスタンスを作成します
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    comment_id = 'comment_id_example' # str | 
    comment_poll_patch = client.CommentPollPatch() # CommentPollPatch | 

    try:
        api_response = api_instance.patch_poll(tenant_id, comment_id, comment_poll_patch)
        print("The response of DefaultApi->patch_poll:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->patch_poll: %s\n" % e)
[inline-code-end]