### Korzystanie z uwierzytelnianych API (DefaultApi)

**Ważne:** Przed wykonaniem uwierzytelnianych żądań musisz ustawić swój klucz API w konfiguracji. Jeśli tego nie zrobisz, żądania zakończą się błędem 401.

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

### Korzystanie z publicznych API (PublicApi)

Publiczne punkty końcowe nie wymagają uwierzytelnienia:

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

### Korzystanie z panelu moderacji (ModerationApi)

`ModerationApi` zasila panel moderatora. Metody są wywoływane w imieniu moderatora poprzez przekazanie tokenu `sso`:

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

### Korzystanie z SSO (Single Sign-On)

SDK zawiera narzędzia do generowania bezpiecznych tokenów SSO:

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

Dla prostego SSO (mniej bezpieczne, do testów):

```python
from sso import FastCommentsSSO, SimpleSSOUserData

user_data = SimpleSSOUserData(
    username="johndoe",
    email="user@example.com"
)

sso = FastCommentsSSO.new_simple(user_data)
sso_token = sso.create_token()
```

Subskrypcje na żywo (PubSub)

Moduł `pubsub` pozwala subskrybować zdarzenia komentarzy w czasie rzeczywistym (nowe komentarze, głosy, edycje, powiadomienia itd.) przez WebSocket, odwzorowując `LiveEventSubscriber` z FastComments Java SDK. Wymaga dodatku `pubsub`, który dodaje klienta WebSocket do wygenerowanego klienta API:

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

Subskrybent uruchamia połączenie w tle na wątku demona, automatycznie ponawia połączenie z losowym opóźnieniem (jitter) i po ponownym połączeniu pobiera z punktu końcowego event-log wszystkie zdarzenia, które zostały pominięte podczas rozłączenia. Przekaż opcjonalne wywołanie zwrotne `can_see_comments` (`List[str] -> Dict[str, str]`, zwracające identyfikatory, których użytkownik NIE może zobaczyć), aby odfiltrować zdarzenia dotyczące komentarzy, których użytkownik nie ma prawa oglądać. Ustaw `disable_live_commenting=True`, aby `subscribe_to_changes` stało się operacją pustą (no-op) zwracającą `None`.

### Częste problemy

1. **Błąd 401 "missing-api-key"**: Upewnij się, że ustawiłeś `config.api_key = {"api_key": "YOUR_KEY"}` przed utworzeniem instancji DefaultApi.
2. **Zła klasa API**: Używaj `DefaultApi` dla uwierzytelnianych żądań po stronie serwera, `PublicApi` dla żądań publicznych/po stronie klienta, a `ModerationApi` dla żądań panelu moderatora.
3. **Błędy importu**: Upewnij się, że importujesz z właściwego modułu:
   - Klient API: `from client import ...`
   - Narzędzia SSO: `from sso import ...`
   - Subskrypcje na żywo: `from pubsub import ...` (wymaga dodatku `pubsub`)