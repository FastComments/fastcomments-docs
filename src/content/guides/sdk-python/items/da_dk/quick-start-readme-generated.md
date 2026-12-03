### Brug af autentificerede API'er (DefaultApi)

**Vigtigt:** Du skal angive din API-nøgle i Configuration, før du foretager autentificerede kald. Hvis du ikke gør det, vil kaldene fejle med en 401-fejl.

```python
from client import ApiClient, Configuration, DefaultApi
from client.models import CreateAPISSOUserData

# Opret og konfigurer API-klienten
config = Configuration()
config.host = "https://fastcomments.com"

# PÅKRÆVET: Angiv din API-nøgle (få den fra dit FastComments-dashboard)
config.api_key = {"api_key": "YOUR_API_KEY_HERE"}

# Opret API-instansen med den konfigurerede klient
api_client = ApiClient(configuration=config)
api = DefaultApi(api_client)

# Nu kan du foretage autentificerede API-kald
try:
    # Eksempel: Tilføj en SSO-bruger
    user_data = CreateAPISSOUserData(
        id="user-123",
        email="user@example.com",
        display_name="John Doe"
    )

    response = api.add_sso_user("YOUR_TENANT_ID", user_data)
    print(f"User created: {response}")

except Exception as e:
    print(f"Error: {e}")
    # Almindelige fejl:
    # - 401: API-nøglen mangler eller er ugyldig
    # - 400: Validering af forespørgslen fejlede
```

### Brug af offentlige API'er (PublicApi)

Offentlige endpoints kræver ikke autentificering:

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

### Brug af modereringsdashboardet (ModerationApi)

`ModerationApi` driver moderatorens dashboard. Metoder kaldes på vegne af en moderator ved at sende et `sso`-token:

```python
from client import ApiClient, Configuration, ModerationApi
from client.api.moderation_api import GetCountOptions

config = Configuration()
config.host = "https://fastcomments.com"

api_client = ApiClient(configuration=config)
moderation_api = ModerationApi(api_client)

try:
    # Tæl de kommentarer, der venter på moderering
    response = moderation_api.get_count(GetCountOptions(sso="SSO_TOKEN"))
    print(response)
except Exception as e:
    print(f"Error: {e}")
```

### Brug af SSO (Single Sign-On)

SDK'et indeholder værktøjer til at generere sikre SSO-tokens:

```python
from sso import FastCommentsSSO, SecureSSOUserData

# Opret brugerdata (id, email og username er påkrævet)
user_data = SecureSSOUserData(
    id="user-123",
    email="user@example.com",
    username="johndoe",
    avatar="https://example.com/avatar.jpg"
)

# Signér den med din API-hemmelighed (HMAC-SHA256)
sso = FastCommentsSSO.new_secure("YOUR_API_SECRET", user_data)

# Generér SSO-tokenet, som skal sendes til widgeten eller et API-kald
sso_token = sso.create_token()

# Brug dette token i din frontend eller send det med API-kald
print(f"SSO Token: {sso_token}")
```

Til simpel SSO (mindre sikker, til test):

```python
from sso import FastCommentsSSO, SimpleSSOUserData

user_data = SimpleSSOUserData(
    username="johndoe",
    email="user@example.com"
)

sso = FastCommentsSSO.new_simple(user_data)
sso_token = sso.create_token()
```

### Live-abonnementer (PubSub)

Modulet `pubsub` giver dig mulighed for at abonnere på realtidshændelser for kommentarer (nye kommentarer, stemmer, redigeringer, notifikationer osv.) over en WebSocket og spejler FastComments Java SDK's `LiveEventSubscriber`. Det kræver `pubsub`-extra'en, som tilføjer en WebSocket-klient oven på den genererede API-klient:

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
    user_id_ws="a-unique-presence-id",  # f.eks. en UUID for denne session
    handle_live_event=handle_live_event,
    on_connection_status_change=lambda connected, last_event_time: print(
        f"connected={connected}"
    ),
    region=None,  # sæt til "eu" for EU-regionen
)

# ...senere, når du ikke længere vil have opdateringer:
result.close()
```

Subscriber'en kører forbindelsen på en baggrunds-daemon-tråd, genopretter forbindelsen transparent med jitter og henter ved genoprettelse alle hændelser, der er gået tabt, mens der ikke var forbindelse, fra event-log-endpointet. Send en valgfri `can_see_comments`-callback (`List[str] -> Dict[str, str]`, som returnerer de id'er, brugeren IKKE må se) for at filtrere hændelser for kommentarer, som brugeren ikke har tilladelse til at se. Sæt `disable_live_commenting=True` for at gøre `subscribe_to_changes` til en no-op, der returnerer `None`.

### Almindelige problemer

1. **401 "missing-api-key"-fejl**: Sørg for, at du har sat `config.api_key = {"api_key": "YOUR_KEY"}`, før du opretter DefaultApi-instansen.
2. **Forkert API-klasse**: Brug `DefaultApi` til autentificerede server-side-kald, `PublicApi` til client-side/offentlige kald og `ModerationApi` til kald fra moderatorens dashboard.
3. **Importfejl**: Sørg for, at du importerer fra det korrekte modul:
   - API-klient: `from client import ...`
   - SSO-værktøjer: `from sso import ...`
   - Live-abonnementer: `from pubsub import ...` (kræver `pubsub`-extra'en)