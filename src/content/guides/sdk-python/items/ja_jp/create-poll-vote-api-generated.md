投票に投票する、または既存の投票を別の選択肢に移動します。投票者は1つの投票につき最大1票しか持てないため、同じ投票者に対して再度このAPIを呼び出すと、票が追加されるのではなく移動されます。

このAPIはサイトの投票設定に従います。ログインユーザーのみ投票可能に設定されている場合、anonUserId だけを指定した投票は拒否され、匿名投票はIPごと・投票ごとにレート制限されます。

## パラメーター

| 名前 | 型 | 場所 | 必須 | 説明 |
|------|------|----------|----------|-------------|
| tenantId | string | query | はい |  |

## レスポンス

戻り値: [`CreatePollVoteResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/create_poll_vote_response.py)

## 例

[inline-code-attrs-start title = 'create_poll_vote の例'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.models.create_poll_vote_body import CreatePollVoteBody
from client.models.create_poll_vote_response import CreatePollVoteResponse
from client.rest import ApiException
from pprint import pprint

# ホストの定義は任意で、デフォルトは https://fastcomments.com です
# サポートされているすべての設定パラメーターの一覧は configuration.py を参照してください。
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# クライアントは API サーバーのセキュリティポリシーに従って
# 認証および認可パラメーターを設定する必要があります。
# 各認証方式の例を以下に示します。ご自身の認証ユースケースに
# 合う例を使用してください。

# APIキー認証の設定: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# 必要に応じて、APIキーにプレフィックス(例: Bearer)を設定する場合は以下のコメントを解除してください
# configuration.api_key_prefix['api_key'] = 'Bearer'

# APIクライアントのインスタンスを含むコンテキストに入ります
with client.ApiClient(configuration) as api_client:
    # APIクラスのインスタンスを作成します
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    create_poll_vote_body = client.CreatePollVoteBody() # CreatePollVoteBody | 

    try:
        api_response = api_instance.create_poll_vote(tenant_id, create_poll_vote_body)
        print("The response of DefaultApi->create_poll_vote:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->create_poll_vote: %s\n" % e)
[inline-code-end]