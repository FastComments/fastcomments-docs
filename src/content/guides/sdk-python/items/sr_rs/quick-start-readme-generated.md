### Коришћење аутентификованих API-ја (DefaultApi)

**Важно:** Морате поставити свој API кључ на Configuration пре слања аутентификованих захтева. Ако то не урадите, захтеви ће пасти са грешком 401.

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

### Коришћење јавних API-ја (PublicApi)

Јавни крајње тачке не захтевају аутентификацију:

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

### Коришћење контролне табле за модерацију (ModerationApi)

`ModerationApi` покреће контролну таблу модератора. Методе се позивају у име модератора прослеђивањем `sso` токена:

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

### Коришћење SSO (јединственог пријављивања)

SDK укључује помоћне алатке за генерисање безбедних SSO токена:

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

За једноставно SSO (мање безбедно, за тестирање):

```python
from sso import FastCommentsSSO, SimpleSSOUserData

user_data = SimpleSSOUserData(
    username="johndoe",
    email="user@example.com"
)

sso = FastCommentsSSO.new_simple(user_data)
sso_token = sso.create_token()
```

### Живе претплате (PubSub)

Модул `pubsub` вам омогућава да се претплатите на догађаје коментара у реалном времену (нови коментари, гласови, измене, обавештења итд.) преко WebSocket-а, пресликавајући `LiveEventSubscriber` из FastComments Java SDK-а. Захтева `pubsub` додатак, који додаје WebSocket клијент преко генерисаног API клијента:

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

Претплатник покреће везу на позадинској daemon нити, транспарентно се поново повезује са случајним одлагањем (jitter) и приликом поновног повезивања преузима све догађаје који су пропуштени током прекида везе са крајње тачке евиденције догађаја. Проследите опциони `can_see_comments` повратни позив (`List[str] -> Dict[str, str]`, који враћа идентификаторе које корисник НЕ сме да види) да бисте филтрирали догађаје за коментаре које корисник није овлаштен да види. Поставите `disable_live_commenting=True` да `subscribe_to_changes` постане операција без дејства која враћа `None`.

### Уобичајени проблеми

1. **Грешка 401 "missing-api-key"**: Проверите да ли сте поставили `config.api_key = {"api_key": "YOUR_KEY"}` пре креирања DefaultApi инстанце.
2. **Погрешна API класа**: Користите `DefaultApi` за серверске аутентификоване захтеве, `PublicApi` за клијентске/јавне захтеве и `ModerationApi` за захтеве контролне табле модератора.
3. **Грешке при увозу**: Проверите да ли увозите из исправног модула:
   - API клијент: `from client import ...`
   - SSO алатке: `from sso import ...`
   - Живе претплате: `from pubsub import ...` (захтева `pubsub` додатак)