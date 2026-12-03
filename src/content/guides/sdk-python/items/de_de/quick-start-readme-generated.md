### Verwendung authentifizierter APIs (DefaultApi)

**Wichtig:** Sie müssen Ihren API-Schlüssel in der Configuration festlegen, bevor Sie authentifizierte Anfragen stellen. Andernfalls schlagen die Anfragen mit einem 401-Fehler fehl.

```python
from client import ApiClient, Configuration, DefaultApi
from client.models import CreateAPISSOUserData

# API-Client erstellen und konfigurieren
config = Configuration()
config.host = "https://fastcomments.com"

# ERFORDERLICH: Legen Sie Ihren API-Schlüssel fest (erhalten Sie diesen aus Ihrem FastComments-Dashboard)
config.api_key = {"api_key": "YOUR_API_KEY_HERE"}

# API-Instanz mit dem konfigurierten Client erstellen
api_client = ApiClient(configuration=config)
api = DefaultApi(api_client)

# Jetzt können Sie authentifizierte API-Aufrufe tätigen
try:
    # Beispiel: Einen SSO-Benutzer hinzufügen
    user_data = CreateAPISSOUserData(
        id="user-123",
        email="user@example.com",
        display_name="John Doe"
    )

    response = api.add_sso_user("YOUR_TENANT_ID", user_data)
    print(f"User created: {response}")

except Exception as e:
    print(f"Error: {e}")
    # Häufige Fehler:
    # - 401: API-Schlüssel fehlt oder ist ungültig
    # - 400: Anfragevalidierung fehlgeschlagen
```

### Verwendung öffentlicher APIs (PublicApi)

Öffentliche Endpunkte erfordern keine Authentifizierung:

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

### Verwendung des Moderations-Dashboards (ModerationApi)

Die `ModerationApi` bildet das Moderator-Dashboard ab. Methoden werden im Namen eines Moderators aufgerufen, indem ein `sso`-Token übergeben wird:

```python
from client import ApiClient, Configuration, ModerationApi
from client.api.moderation_api import GetCountOptions

config = Configuration()
config.host = "https://fastcomments.com"

api_client = ApiClient(configuration=config)
moderation_api = ModerationApi(api_client)

try:
    # Kommentare zählen, die auf Moderation warten
    response = moderation_api.get_count(GetCountOptions(sso="SSO_TOKEN"))
    print(response)
except Exception as e:
    print(f"Error: {e}")
```

### Verwendung von SSO (Single Sign-On)

Das SDK enthält Hilfsfunktionen zum Generieren sicherer SSO-Tokens:

```python
from sso import FastCommentsSSO, SecureSSOUserData

# Benutzerdaten erstellen (id, email und username sind erforderlich)
user_data = SecureSSOUserData(
    id="user-123",
    email="user@example.com",
    username="johndoe",
    avatar="https://example.com/avatar.jpg"
)

# Mit Ihrem API-Geheimnis signieren (HMAC-SHA256)
sso = FastCommentsSSO.new_secure("YOUR_API_SECRET", user_data)

# SSO-Token generieren, um ihn an das Widget oder einen API-Aufruf zu übergeben
sso_token = sso.create_token()

# Verwenden Sie diesen Token in Ihrem Frontend oder übergeben Sie ihn an API-Aufrufe
print(f"SSO Token: {sso_token}")
```

Für einfaches SSO (weniger sicher, zum Testen):

```python
from sso import FastCommentsSSO, SimpleSSOUserData

user_data = SimpleSSOUserData(
    username="johndoe",
    email="user@example.com"
)

sso = FastCommentsSSO.new_simple(user_data)
sso_token = sso.create_token()
```

### Live-Abonnements (PubSub)

Das `pubsub`-Modul ermöglicht es Ihnen, Echtzeit-Kommentarereignisse (neue Kommentare, Stimmen, Bearbeitungen, Benachrichtigungen usw.) über ein WebSocket zu abonnieren, analog zum `LiveEventSubscriber` des FastComments Java SDK. Es erfordert das `pubsub`-Extra, das einen WebSocket-Client auf dem generierten API-Client hinzufügt:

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
    user_id_ws="a-unique-presence-id",  # z. B. eine UUID für diese Sitzung
    handle_live_event=handle_live_event,
    on_connection_status_change=lambda connected, last_event_time: print(
        f"connected={connected}"
    ),
    region=None,  # auf "eu" setzen für die EU-Region
)

# ...später, wenn Sie keine Updates mehr wünschen:
result.close()
```

Der Subscriber führt die Verbindung in einem Hintergrund-Daemon-Thread aus, verbindet sich transparent mit Jitter neu und ruft beim Wiederverbinden alle Ereignisse ab, die während der Trennung vom Event-Log-Endpunkt verpasst wurden. Übergeben Sie einen optionalen `can_see_comments`-Callback (`List[str] -> Dict[str, str]`, der die IDs zurückgibt, die der Benutzer NICHT sehen darf), um Ereignisse für Kommentare herauszufiltern, die der Benutzer nicht sehen darf. Setzen Sie `disable_live_commenting=True`, um `subscribe_to_changes` zu einem No-Op zu machen, das `None` zurückgibt.

### Häufige Probleme

1. **401 "missing-api-key"-Fehler**: Stellen Sie sicher, dass Sie `config.api_key = {"api_key": "YOUR_KEY"}` festgelegt haben, bevor Sie die DefaultApi-Instanz erstellen.
2. **Falsche API-Klasse**: Verwenden Sie `DefaultApi` für serverseitige authentifizierte Anfragen, `PublicApi` für clientseitige/öffentliche Anfragen und `ModerationApi` für Moderator-Dashboard-Anfragen.
3. **Importfehler**: Stellen Sie sicher, dass Sie aus dem richtigen Modul importieren:
   - API-Client: `from client import ...`
   - SSO-Hilfsfunktionen: `from sso import ...`
   - Live-Abonnements: `from pubsub import ...` (benötigt das `pubsub`-Extra)