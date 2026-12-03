### 認証付きAPIの利用 (DefaultApi)

**重要:** 認証付きリクエストを行う前に、ConfigurationにAPIキーを設定する必要があります。設定しない場合、リクエストは401エラーで失敗します。

```python
from client import ApiClient, Configuration, DefaultApi
from client.models import CreateAPISSOUserData

# APIクライアントを作成・設定する
config = Configuration()
config.host = "https://fastcomments.com"

# 必須: APIキーを設定する(FastCommentsダッシュボードから取得してください)
config.api_key = {"api_key": "YOUR_API_KEY_HERE"}

# 設定済みのクライアントでAPIインスタンスを作成する
api_client = ApiClient(configuration=config)
api = DefaultApi(api_client)

# これで認証付きAPI呼び出しが可能になります
try:
    # 例: SSOユーザーを追加する
    user_data = CreateAPISSOUserData(
        id="user-123",
        email="user@example.com",
        display_name="John Doe"
    )

    response = api.add_sso_user("YOUR_TENANT_ID", user_data)
    print(f"User created: {response}")

except Exception as e:
    print(f"Error: {e}")
    # よくあるエラー:
    # - 401: APIキーが未設定または無効
    # - 400: リクエストのバリデーションに失敗
```

### 公開APIの利用 (PublicApi)

公開エンドポイントは認証を必要としません:

```python
from client import ApiClient, Configuration, PublicApi

config = Configuration()
config.host = "https://fastcomments.com"

api_client = ApiClient(configuration=config)
public_api = PublicApi(api_client)

try:
    response = public_api.get_comments_public("YOUR_TENANT_ID", "page-url-id")
    print(response)
except Exception as e:
    print(f"Error: {e}")
```

### モデレーションダッシュボードの利用 (ModerationApi)

`ModerationApi` はモデレーターダッシュボードを支えています。メソッドは `sso` トークンを渡すことで、モデレーターの代理として呼び出されます:

```python
from client import ApiClient, Configuration, ModerationApi
from client.api.moderation_api import GetCountOptions

config = Configuration()
config.host = "https://fastcomments.com"

api_client = ApiClient(configuration=config)
moderation_api = ModerationApi(api_client)

try:
    # モデレーション待ちのコメント数を取得する
    response = moderation_api.get_count(GetCountOptions(sso="SSO_TOKEN"))
    print(response)
except Exception as e:
    print(f"Error: {e}")
```

### SSO (シングルサインオン) の利用

SDKには、セキュアなSSOトークンを生成するユーティリティが含まれています:

```python
from sso import FastCommentsSSO, SecureSSOUserData

# ユーザーデータを作成する(id、email、usernameは必須)
user_data = SecureSSOUserData(
    id="user-123",
    email="user@example.com",
    username="johndoe",
    avatar="https://example.com/avatar.jpg"
)

# APIシークレットで署名する(HMAC-SHA256)
sso = FastCommentsSSO.new_secure("YOUR_API_SECRET", user_data)

# ウィジェットやAPI呼び出しに渡すSSOトークンを生成する
sso_token = sso.create_token()

# このトークンをフロントエンドで使用するか、API呼び出しに渡してください
print(f"SSO Token: {sso_token}")
```

シンプルなSSOの場合(セキュリティが低く、テスト用):

```python
from sso import FastCommentsSSO, SimpleSSOUserData

user_data = SimpleSSOUserData(
    username="johndoe",
    email="user@example.com"
)

sso = FastCommentsSSO.new_simple(user_data)
sso_token = sso.create_token()
```

### ライブサブスクリプション (PubSub)

`pubsub` モジュールを使用すると、WebSocket経由でリアルタイムのコメントイベント(新規コメント、投票、編集、通知など)を購読できます。これはFastComments Java SDKの `LiveEventSubscriber` をミラーリングしたものです。生成されたAPIクライアントの上にWebSocketクライアントを追加する `pubsub` エクストラが必要です:

```bash
pip install "fastcomments[pubsub] @ git+https://github.com/fastcomments/fastcomments-python.git@v3.1.2"
```

```python
from pubsub import LiveEventSubscriber

subscriber = LiveEventSubscriber()

def handle_live_event(event):
    print(f"Live event: {event.type}")
    if event.comment:
        print(f"  comment: {event.comment.comment}")

result = subscriber.subscribe_to_changes(
    tenant_id_ws="YOUR_TENANT_ID",
    url_id="page-url-id",
    url_id_ws="page-url-id",
    user_id_ws="a-unique-presence-id",  # 例: このセッション用のUUID
    handle_live_event=handle_live_event,
    on_connection_status_change=lambda connected, last_event_time: print(
        f"connected={connected}"
    ),
    region=None,  # EUリージョンの場合は "eu" を設定
)

# ...後で、更新が不要になったら:
result.close()
```

サブスクライバーはバックグラウンドのデーモンスレッド上で接続を実行し、ジッター付きで透過的に再接続し、切断中に発生したイベントを再接続時にイベントログエンドポイントから取得します。ユーザーが閲覧を許可されていないコメントのイベントをフィルタリングするには、オプションの `can_see_comments` コールバック(`List[str] -> Dict[str, str]`、ユーザーが閲覧できないIDを返す)を渡します。`disable_live_commenting=True` を設定すると、`subscribe_to_changes` は `None` を返すno-opになります。

### よくある問題

1. **401 "missing-api-key" エラー**: DefaultApiインスタンスを作成する前に `config.api_key = {"api_key": "YOUR_KEY"}` を設定していることを確認してください。
2. **APIクラスの誤り**: サーバーサイドの認証付きリクエストには `DefaultApi` を、クライアントサイド/公開リクエストには `PublicApi` を、モデレーターダッシュボードのリクエストには `ModerationApi` を使用してください。
3. **インポートエラー**: 正しいモジュールからインポートしていることを確認してください:
   - APIクライアント: `from client import ...`
   - SSOユーティリティ: `from sso import ...`
   - ライブサブスクリプション: `from pubsub import ...` (`pubsub` エクストラが必要)