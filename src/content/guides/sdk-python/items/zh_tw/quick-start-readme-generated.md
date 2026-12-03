### 使用已驗證的 API(DefaultApi)

**重要:** 在進行已驗證的請求之前,您必須在 Configuration 上設定您的 API 金鑰。否則,請求將會失敗並回傳 401 錯誤。

```python
from client import ApiClient, Configuration, DefaultApi
from client.models import CreateAPISSOUserData

# 建立並設定 API 用戶端
config = Configuration()
config.host = "https://fastcomments.com"

# 必填:設定您的 API 金鑰(從您的 FastComments 儀表板取得)
config.api_key = {"api_key": "YOUR_API_KEY_HERE"}

# 使用已設定的用戶端建立 API 實例
api_client = ApiClient(configuration=config)
api = DefaultApi(api_client)

# 現在您可以進行已驗證的 API 呼叫
try:
    # 範例:新增一個 SSO 使用者
    user_data = CreateAPISSOUserData(
        id="user-123",
        email="user@example.com",
        display_name="John Doe"
    )

    response = api.add_sso_user("YOUR_TENANT_ID", user_data)
    print(f"User created: {response}")

except Exception as e:
    print(f"Error: {e}")
    # 常見錯誤:
    # - 401:API 金鑰缺失或無效
    # - 400:請求驗證失敗
```

### 使用公開 API(PublicApi)

公開端點不需要驗證:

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

### 使用審核儀表板(ModerationApi)

`ModerationApi` 為審核員儀表板提供支援。透過傳遞 `sso` 權杖,方法會代表審核員被呼叫:

```python
from client import ApiClient, Configuration, ModerationApi
from client.api.moderation_api import GetCountOptions

config = Configuration()
config.host = "https://fastcomments.com"

api_client = ApiClient(configuration=config)
moderation_api = ModerationApi(api_client)

try:
    # 統計等待審核的留言數量
    response = moderation_api.get_count(GetCountOptions(sso="SSO_TOKEN"))
    print(response)
except Exception as e:
    print(f"Error: {e}")
```

### 使用 SSO(單一登入)

SDK 包含用於產生安全 SSO 權杖的工具:

```python
from sso import FastCommentsSSO, SecureSSOUserData

# 建立使用者資料(id、email 和 username 為必填)
user_data = SecureSSOUserData(
    id="user-123",
    email="user@example.com",
    username="johndoe",
    avatar="https://example.com/avatar.jpg"
)

# 使用您的 API 密鑰簽署(HMAC-SHA256)
sso = FastCommentsSSO.new_secure("YOUR_API_SECRET", user_data)

# 產生要傳遞給小工具或 API 呼叫的 SSO 權杖
sso_token = sso.create_token()

# 在您的前端使用此權杖,或傳遞給 API 呼叫
print(f"SSO Token: {sso_token}")
```

對於簡單的 SSO(較不安全,適合測試用):

```python
from sso import FastCommentsSSO, SimpleSSOUserData

user_data = SimpleSSOUserData(
    username="johndoe",
    email="user@example.com"
)

sso = FastCommentsSSO.new_simple(user_data)
sso_token = sso.create_token()
```

即時訂閱(PubSub)

`pubsub` 模組讓您可以透過 WebSocket 訂閱即時留言事件(新留言、投票、編輯、通知等),對應 FastComments Java SDK 的 `LiveEventSubscriber`。它需要 `pubsub` extra,該 extra 會在產生的 API 用戶端之上新增一個 WebSocket 用戶端:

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
    user_id_ws="a-unique-presence-id",  # 例如此工作階段的 UUID
    handle_live_event=handle_live_event,
    on_connection_status_change=lambda connected, last_event_time: print(
        f"connected={connected}"
    ),
    region=None,  # 設定為 "eu" 以使用歐盟地區
)

# ...稍後,當您不再需要更新時:
result.close()
```

訂閱者會在背景守護執行緒上執行連線,以帶有抖動的方式透明地重新連線,並在重新連線時從事件日誌端點擷取斷線期間錯過的任何事件。傳遞一個選用的 `can_see_comments` 回呼(`List[str] -> Dict[str, str]`,回傳使用者「不可」看到的 id),以過濾掉使用者無權查看的留言事件。設定 `disable_live_commenting=True` 可讓 `subscribe_to_changes` 變成回傳 `None` 的無操作。

### 常見問題

1. **401 "missing-api-key" 錯誤**:請確保在建立 DefaultApi 實例之前已設定 `config.api_key = {"api_key": "YOUR_KEY"}`。
2. **使用了錯誤的 API 類別**:伺服器端的已驗證請求請使用 `DefaultApi`,用戶端/公開請求請使用 `PublicApi`,審核員儀表板請求請使用 `ModerationApi`。
3. **匯入錯誤**:請確保從正確的模組匯入:
   - API 用戶端:`from client import ...`
   - SSO 工具:`from sso import ...`
   - 即時訂閱:`from pubsub import ...`(需要 `pubsub` extra)