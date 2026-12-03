### Utilisation des API authentifiées (DefaultApi)

**Important :** Vous devez définir votre clé API sur la Configuration avant de faire des requêtes authentifiées. Sinon, les requêtes échoueront avec une erreur 401.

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

### Utilisation des API publiques (PublicApi)

Les points de terminaison publics ne nécessitent pas d'authentification :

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

### Utilisation du tableau de bord de modération (ModerationApi)

Le `ModerationApi` alimente le tableau de bord du modérateur. Les méthodes sont appelées au nom d'un modérateur en passant un jeton `sso` :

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

### Utilisation du SSO (Single Sign-On)

Le SDK inclut des utilitaires pour générer des jetons SSO sécurisés :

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

Pour un SSO simple (moins sécurisé, pour les tests) :

```python
from sso import FastCommentsSSO, SimpleSSOUserData

user_data = SimpleSSOUserData(
    username="johndoe",
    email="user@example.com"
)

sso = FastCommentsSSO.new_simple(user_data)
sso_token = sso.create_token()
```

### Abonnements en direct (PubSub)

Le module `pubsub` vous permet de vous abonner aux événements de commentaires en temps réel (nouveaux commentaires, votes, modifications, notifications, etc.) via un WebSocket, à l'image du `LiveEventSubscriber` du SDK Java FastComments. Il nécessite l'extra `pubsub`, qui ajoute un client WebSocket par-dessus le client API généré :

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

Le subscriber exécute la connexion sur un thread daemon en arrière-plan, se reconnecte de manière transparente avec un délai aléatoire (jitter), et récupère les événements manqués pendant la déconnexion depuis le point de terminaison event-log lors de la reconnexion. Passez un callback optionnel `can_see_comments` (`List[str] -> Dict[str, str]`, retournant les identifiants que l'utilisateur ne doit PAS voir) pour filtrer les événements des commentaires que l'utilisateur n'est pas autorisé à consulter. Définissez `disable_live_commenting=True` pour que `subscribe_to_changes` devienne une opération sans effet retournant `None`.

### Problèmes courants

1. **Erreur 401 « missing-api-key »** : Assurez-vous d'avoir défini `config.api_key = {"api_key": "YOUR_KEY"}` avant de créer l'instance DefaultApi.
2. **Mauvaise classe API** : Utilisez `DefaultApi` pour les requêtes authentifiées côté serveur, `PublicApi` pour les requêtes côté client/publiques, et `ModerationApi` pour les requêtes du tableau de bord de modération.
3. **Erreurs d'importation** : Assurez-vous d'importer depuis le bon module :
   - Client API : `from client import ...`
   - Utilitaires SSO : `from sso import ...`
   - Abonnements en direct : `from pubsub import ...` (nécessite l'extra `pubsub`)