### Використання автентифікованих API (DefaultApi)

**Важливо:** Перед виконанням автентифікованих запитів необхідно встановити ваш API-ключ у Configuration. Якщо цього не зробити, запити завершаться помилкою 401.

```python
from client import ApiClient, Configuration, DefaultApi
from client.models import CreateAPISSOUserData

# Create and configure the API client
config = Configuration()
config.host = "https://fastcomments.com"

# REQUIRED: Set your API key (get this from your FastComments dashboard)
config.api_key = {"api_key": "YOUR_API_KEY_HERE"}

# Create the API instance with the configured client
api_client = ApiClient(configuration=config)
api = DefaultApi(api_client)

# Now you can make authenticated API calls
try:
    # Example: Add an SSO user
    user_data = CreateAPISSOUserData(
        id="user-123",
        email="user@example.com",
        display_name="John Doe"
    )

    response = api.add_sso_user("YOUR_TENANT_ID", user_data)
    print(f"User created: {response}")

except Exception as e:
    print(f"Error: {e}")
    # Common errors:
    # - 401: API key is missing or invalid
    # - 400: Request validation failed
```

### Використання публічних API (PublicApi)

Публічні кінцеві точки не потребують автентифікації:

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

### Використання панелі модерації (ModerationApi)

`ModerationApi` забезпечує роботу панелі модерації. Методи викликаються від імені модератора шляхом передачі токена `sso`:

```python
from client import ApiClient, Configuration, ModerationApi
from client.api.moderation_api import GetCountOptions

config = Configuration()
config.host = "https://fastcomments.com"

api_client = ApiClient(configuration=config)
moderation_api = ModerationApi(api_client)

try:
    # Count the comments awaiting moderation
    response = moderation_api.get_count(GetCountOptions(sso="SSO_TOKEN"))
    print(response)
except Exception as e:
    print(f"Error: {e}")
```

### Використання SSO (єдиний вхід)

SDK містить утиліти для генерації безпечних SSO-токенів:

```python
from sso import FastCommentsSSO, SecureSSOUserData

# Create user data (id, email, and username are required)
user_data = SecureSSOUserData(
    id="user-123",
    email="user@example.com",
    username="johndoe",
    avatar="https://example.com/avatar.jpg"
)

# Sign it with your API secret (HMAC-SHA256)
sso = FastCommentsSSO.new_secure("YOUR_API_SECRET", user_data)

# Generate the SSO token to pass to the widget or an API call
sso_token = sso.create_token()

# Use this token in your frontend or pass to API calls
print(f"SSO Token: {sso_token}")
```

Для простого SSO (менш безпечний варіант, для тестування):

```python
from sso import FastCommentsSSO, SimpleSSOUserData

user_data = SimpleSSOUserData(
    username="johndoe",
    email="user@example.com"
)

sso = FastCommentsSSO.new_simple(user_data)
sso_token = sso.create_token()
```

### Живі підписки (PubSub)

Модуль `pubsub` дозволяє підписуватися на події коментарів у реальному часі (нові коментарі, голоси, редагування, сповіщення тощо) через WebSocket, повторюючи функціональність `LiveEventSubscriber` з Java SDK FastComments. Він потребує додаткової залежності `pubsub`, яка додає WebSocket-клієнт поверх згенерованого API-клієнта:

```bash
pip install "fastcomments[pubsub] @ git+https://github.com/fastcomments/fastcomments-python.git@v3.1.1"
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
    user_id_ws="a-unique-presence-id",  # e.g. a UUID for this session
    handle_live_event=handle_live_event,
    on_connection_status_change=lambda connected, last_event_time: print(
        f"connected={connected}"
    ),
    region=None,  # set to "eu" for the EU region
)

# ...later, when you no longer want updates:
result.close()
```

Підписник запускає з'єднання у фоновому потоці-демоні, прозоро перепідключається з випадковою затримкою (jitter) та після повторного з'єднання завантажує пропущені події з кінцевої точки журналу подій (event-log). Передайте необов'язковий зворотний виклик `can_see_comments` (`List[str] -> Dict[str, str]`, який повертає ідентифікатори, які користувач НЕ може бачити), щоб відфільтрувати події для коментарів, недоступних користувачеві. Встановіть `disable_live_commenting=True`, щоб зробити `subscribe_to_changes` операцією без дій, яка повертає `None`.

### Поширені проблеми

1. **Помилка 401 "missing-api-key"**: Переконайтеся, що ви встановили `config.api_key = {"api_key": "YOUR_KEY"}` перед створенням екземпляра DefaultApi.
2. **Неправильний клас API**: Використовуйте `DefaultApi` для серверних автентифікованих запитів, `PublicApi` для клієнтських/публічних запитів, а `ModerationApi` для запитів панелі модерації.
3. **Помилки імпорту**: Переконайтеся, що ви імпортуєте з правильного модуля:
   - API-клієнт: `from client import ...`
   - Утиліти SSO: `from sso import ...`
   - Живі підписки: `from pubsub import ...` (потрібна додаткова залежність `pubsub`)