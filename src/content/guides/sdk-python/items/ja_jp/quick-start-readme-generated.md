### 認証付きAPIの利用 (DefaultApi)

**重要:** 認証付きリクエストを行う前に、ConfigurationにAPIキーを設定する必要があります。設定しない場合、リクエストは401エラーで失敗します。

```python
from client import ApiClient, Configuration, DefaultApi
from client.models import CreateAPISSOUserData

# APIクライアントを作成して設定する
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

SDKには、セキュアなSSOトークンを生成するためのユーティリティが含まれています:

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

シンプルなSSO(セキュリティが低く、テスト用)の場合:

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

`pubsub` モジュールを使用すると、WebSocket経由でリアルタイムのコメントイベント(新規コメント、投票、編集、通知など)を購読できます。これはFastComments Java SDKの `LiveEventSubscriber` に相当します。生成されたAPIクライアントにWebSocketクライアントを追加する `pubsub` エクストラが必要です:

```bash
pip install "fastcomments[pubsub] @ git+https://github.com/fastcomments/fastcomments-python.git@v4.0.0"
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

# ...後で更新が不要になった場合:
result.close()
```

サブスクライバーはバックグラウンドのデーモンスレッド上で接続を実行し、ジッター付きで透過的に再接続し、切断中に取りこぼしたイベントを再接続時にイベントログエンドポイントから取得します。ユーザーが閲覧を許可されていないコメントのイベントを除外するには、オプションの `can_see_comments` コールバック(`List[str] -> Dict[str, str]`、ユーザーが見てはいけないIDを返す)を渡してください。`disable_live_commenting=True` を設定すると、`subscribe_to_changes` は `None` を返す何もしない操作になります。

### よくある問題

1. **401 "missing-api-key" エラー**: DefaultApiインスタンスを作成する前に `config.api_key = {"api_key": "YOUR_KEY"}` を設定しているか確認してください。
2. **APIクラスの誤り**: サーバーサイドの認証付きリクエストには `DefaultApi`、クライアントサイド/公開リクエストには `PublicApi`、モデレーターダッシュボードのリクエストには `ModerationApi` を使用してください。
3. **インポートエラー**: 正しいモジュールからインポートしているか確認してください:
   - APIクライアント: `from client import ...`
   - SSOユーティリティ: `from sso import ...`
   - ライブサブスクリプション: `from pubsub import ...` (`pubsub` エクストラが必要)