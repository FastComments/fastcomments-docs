## パラメータ

| 名前 | 型 | 場所 | 必須 | 説明 |
|------|------|----------|----------|-------------|
| tenantId | string | query | はい | 監査ログを読み取る対象のテナント。 |
| limit | integer | query | いいえ | 返すログの件数。最大10000、デフォルトは1000。 |
| skip | integer | query | いいえ | ページングのためにスキップするログの件数。 |
| order | string | query | いいえ | イベント時刻のソート方向。デフォルトはDESC(新しい順)。 |
| after | integer | query | いいえ |  |
| before | integer | query | いいえ |  |
| username | string | query | いいえ | このユーザー名によって実行されたイベントのみを返します。 |
| ip | string | query | いいえ | このIPアドレスからのイベントのみを返します。 |
| crudType | string | query | いいえ | このタイプのイベントのみを返します: c、r、u、d、または login。 |
| resourceName | string | query | いいえ | このリソースのイベントのみを返します。例: User や Moderator。 |
| targetId | string | query | いいえ | 影響を受けたオブジェクトがこのidを持つイベントのみを返します。 |
| target | string | query | いいえ | 影響を受けたオブジェクトのラベル(ユーザー名やメールアドレスなど)に対する大文字小文字を区別しない部分一致。 |
| includeManagedTenants | boolean | query | いいえ | このテナントが管理するテナントからのイベントも返します。 |

## レスポンス

戻り値: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_audit_logs_response.py)

## 例

[inline-code-attrs-start title = 'get_audit_logs の例'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.api.default_api import GetAuditLogsOptions
from client.models.get_audit_logs_response import GetAuditLogsResponse
from client.models.sortdir import SORTDIR
from client.rest import ApiException
from pprint import pprint

# ホストの定義は任意で、デフォルトは https://fastcomments.com です
# サポートされているすべての設定パラメータの一覧は configuration.py を参照してください。
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# クライアントはAPIサーバーのセキュリティポリシーに従って
# 認証および認可パラメータを設定する必要があります。
# 各認証方式の例を以下に示します。あなたの認証ユースケースに
# 合う例を使用してください。

# APIキー認証の設定: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# 必要に応じて、APIキーのプレフィックス(例: Bearer)を設定するには以下のコメントを解除してください
# configuration.api_key_prefix['api_key'] = 'Bearer'

# APIクライアントのインスタンスを含むコンテキストに入ります
with client.ApiClient(configuration) as api_client:
    # APIクラスのインスタンスを作成します
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 監査ログを読み取る対象のテナント。
    limit = 56 # int | 返すログの件数。最大10000、デフォルトは1000。(任意)
    skip = 56 # int | ページングのためにスキップするログの件数。(任意)
    order = client.SORTDIR() # SORTDIR | イベント時刻のソート方向。デフォルトはDESC(新しい順)。(任意)
    after = 56 # int |  (任意)
    before = 56 # int |  (任意)
    username = 'username_example' # str | このユーザー名によって実行されたイベントのみを返します。(任意)
    ip = 'ip_example' # str | このIPアドレスからのイベントのみを返します。(任意)
    crud_type = 'crud_type_example' # str | このタイプのイベントのみを返します: c、r、u、d、または login。(任意)
    resource_name = 'resource_name_example' # str | このリソースのイベントのみを返します。例: User や Moderator。(任意)
    target_id = 'target_id_example' # str | 影響を受けたオブジェクトがこのidを持つイベントのみを返します。(任意)
    target = 'target_example' # str | 影響を受けたオブジェクトのラベル(ユーザー名やメールアドレスなど)に対する大文字小文字を区別しない部分一致。(任意)
    include_managed_tenants = True # bool | このテナントが管理するテナントからのイベントも返します。(任意)

    try:
        api_response = api_instance.get_audit_logs(tenant_id, GetAuditLogsOptions(limit=limit, skip=skip, order=order, after=after, before=before, username=username, ip=ip, crud_type=crud_type, resource_name=resource_name, target_id=target_id, target=target, include_managed_tenants=include_managed_tenants))
        print("The response of DefaultApi->get_audit_logs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->get_audit_logs: %s\n" % e)
[inline-code-end]