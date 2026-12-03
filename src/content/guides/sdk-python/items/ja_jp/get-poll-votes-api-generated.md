1つの投票の集計の背後にある個々の投票。古いものから順に表示されます。

投票はコメントに属するため、投票は常に1つの投票(ポール)ずつ読み取られます - commentId が必須です。これにより、すべてのクエリがコレクションが既に持っているインデックスを使用します。

投票のプライバシー設定に従います: 匿名投票の投票内容は読み取ることができません (poll-anonymous)。ここでも、id による取得でも同様です。

## パラメータ

| 名前 | 型 | 場所 | 必須 | 説明 |
|------|------|----------|----------|-------------|
| tenantId | string | query | はい |  |
| commentId | string | query | はい |  |
| voterId | string | query | いいえ |  |
| optionId | string | query | いいえ |  |
| skip | integer | query | いいえ |  |

## レスポンス

戻り値: [`GetPollVotesResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_poll_votes_response.py)

## 例

[inline-code-attrs-start title = 'get_poll_votes の例'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.api.default_api import GetPollVotesOptions
from client.models.get_poll_votes_response import GetPollVotesResponse
from client.rest import ApiException
from pprint import pprint

# ホストの定義は任意で、デフォルトは https://fastcomments.com です
# サポートされているすべての設定パラメータの一覧は configuration.py を参照してください。
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# クライアントは API サーバーのセキュリティポリシーに従って
# 認証および認可パラメータを設定する必要があります。
# 各認証方法の例が以下に示されています。認証のユースケースに
# 合った例を使用してください。

# API キー認証の設定: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# 必要に応じて、API キーにプレフィックス (例: Bearer) を設定するには以下のコメントを解除してください
# configuration.api_key_prefix['api_key'] = 'Bearer'

# API クライアントのインスタンスを使用してコンテキストに入ります
with client.ApiClient(configuration) as api_client:
    # API クラスのインスタンスを作成します
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    comment_id = 'comment_id_example' # str | 
    voter_id = 'voter_id_example' # str |  (任意)
    option_id = 'option_id_example' # str |  (任意)
    skip = 56 # int |  (任意)

    try:
        api_response = api_instance.get_poll_votes(tenant_id, comment_id, GetPollVotesOptions(voter_id=voter_id, option_id=option_id, skip=skip))
        print("The response of DefaultApi->get_poll_votes:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->get_poll_votes: %s\n" % e)
[inline-code-end]