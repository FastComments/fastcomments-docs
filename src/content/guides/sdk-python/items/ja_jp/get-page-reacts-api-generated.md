ページのカスタムリアクション数を取得します。オプションでリアクションしたユーザーも含められます。

## パラメーター

| 名前 | 型 | 場所 | 必須 | 説明 |
|------|------|----------|----------|-------------|
| tenantId | string | query | はい |  |
| urlId | string | query | はい |  |
| includeUserInfo | string | query | いいえ | "public" は非公開プロフィールのユーザーを除外し、"include-private" はそれらを含めます。 |

## レスポンス

戻り値: [`GetPageReactsAPIResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_page_reacts_api_response.py)

## 例

[inline-code-attrs-start title = 'get_page_reacts の例'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.models.get_page_reacts_api_response import GetPageReactsAPIResponse
from client.models.page_react_include_user_info import PageReactIncludeUserInfo
from client.rest import ApiException
from pprint import pprint

# ホストの定義は任意で、デフォルトは https://fastcomments.com です
# サポートされているすべての設定パラメーターの一覧は configuration.py を参照してください。
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# クライアントは API サーバーのセキュリティポリシーに従って
# 認証および認可パラメーターを設定する必要があります。
# 各認証方法の例を以下に示します。ご自身の認証ユースケースに
# 合う例を使用してください。

# API キー認証の設定: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# 必要に応じて、API キーにプレフィックス(例: Bearer)を設定する場合は以下のコメントを解除してください
# configuration.api_key_prefix['api_key'] = 'Bearer'

# API クライアントのインスタンスを持つコンテキストに入ります
with client.ApiClient(configuration) as api_client:
    # API クラスのインスタンスを作成します
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    url_id = 'url_id_example' # str | 
    include_user_info = client.PageReactIncludeUserInfo() # PageReactIncludeUserInfo | \"public\" は非公開プロフィールのユーザーを除外し、\"include-private\" はそれらを含めます。(任意)

    try:
        api_response = api_instance.get_page_reacts(tenant_id, url_id, include_user_info=include_user_info)
        print("The response of DefaultApi->get_page_reacts:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->get_page_reacts: %s\n" % e)
[inline-code-end]