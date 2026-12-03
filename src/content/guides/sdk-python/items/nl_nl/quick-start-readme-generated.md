### Authenticated API's gebruiken (DefaultApi)

**Belangrijk:** U moet uw API-key instellen op de Configuration voordat u geauthenticeerde verzoeken doet. Als u dat niet doet, mislukken verzoeken met een 401-fout.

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

### Publieke API's gebruiken (PublicApi)

Publieke endpoints vereisen geen authenticatie:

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

### Het moderatie-dashboard gebruiken (ModerationApi)

De `ModerationApi` vormt de basis van het moderatoren-dashboard. Methoden worden namens een moderator aangeroepen door een `sso`-token mee te geven:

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

### SSO (Single Sign-On) gebruiken

De SDK bevat hulpprogramma's voor het genereren van veilige SSO-tokens:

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

Voor eenvoudige SSO (minder veilig, voor testen):

```python
from sso import FastCommentsSSO, SimpleSSOUserData

user_data = SimpleSSOUserData(
    username="johndoe",
    email="user@example.com"
)

sso = FastCommentsSSO.new_simple(user_data)
sso_token = sso.create_token()
```

### Live-abonnementen (PubSub)

Met de `pubsub`-module kunt u zich abonneren op real-time commentaargebeurtenissen (nieuwe reacties, stemmen, bewerkingen, meldingen, enz.) via een WebSocket, vergelijkbaar met de `LiveEventSubscriber` van de FastComments Java SDK. Hiervoor is de `pubsub`-extra vereist, die een WebSocket-client toevoegt bovenop de gegenereerde API-client:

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

De subscriber draait de verbinding op een achtergronddaemon-thread, maakt automatisch opnieuw verbinding met jitter en haalt bij het opnieuw verbinden gemiste gebeurtenissen op via het event-log-endpoint. Geef een optionele `can_see_comments`-callback mee (`List[str] -> Dict[str, str]`, die de ids teruggeeft die de gebruiker NIET mag zien) om gebeurtenissen voor reacties te filteren die de gebruiker niet mag bekijken. Stel `disable_live_commenting=True` in om van `subscribe_to_changes` een no-op te maken die `None` teruggeeft.

### Veelvoorkomende problemen

1. **401 "missing-api-key"-fout**: Zorg ervoor dat u `config.api_key = {"api_key": "YOUR_KEY"}` instelt voordat u de DefaultApi-instantie aanmaakt.
2. **Verkeerde API-klasse**: Gebruik `DefaultApi` voor geauthenticeerde server-side verzoeken, `PublicApi` voor client-side/publieke verzoeken en `ModerationApi` voor verzoeken van het moderatoren-dashboard.
3. **Importfouten**: Zorg ervoor dat u uit de juiste module importeert:
   - API-client: `from client import ...`
   - SSO-hulpprogramma's: `from sso import ...`
   - Live-abonnementen: `from pubsub import ...` (vereist de `pubsub`-extra)