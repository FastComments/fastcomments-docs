### Usando APIs Autenticadas (DefaultApi)

**Importante:** Você deve definir sua chave de API na Configuration antes de fazer requisições autenticadas. Caso contrário, as requisições falharão com um erro 401.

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

### Usando APIs Públicas (PublicApi)

Endpoints públicos não requerem autenticação:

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

### Usando o Painel de Moderação (ModerationApi)

A `ModerationApi` alimenta o painel do moderador. Os métodos são chamados em nome de um moderador passando um token `sso`:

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

### Usando SSO (Single Sign-On)

O SDK inclui utilitários para gerar tokens SSO seguros:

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

Para SSO simples (menos seguro, para testes):

```python
from sso import FastCommentsSSO, SimpleSSOUserData

user_data = SimpleSSOUserData(
    username="johndoe",
    email="user@example.com"
)

sso = FastCommentsSSO.new_simple(user_data)
sso_token = sso.create_token()
```

### Assinaturas ao Vivo (PubSub)

O módulo `pubsub` permite assinar eventos de comentários em tempo real (novos comentários, votos, edições, notificações, etc.) por meio de um WebSocket, espelhando o `LiveEventSubscriber` do SDK Java do FastComments. Ele requer o extra `pubsub`, que adiciona um cliente WebSocket sobre o cliente de API gerado:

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

O subscriber executa a conexão em uma thread daemon em segundo plano, reconecta de forma transparente com jitter e busca quaisquer eventos perdidos enquanto desconectado no endpoint de event-log ao reconectar. Passe um callback opcional `can_see_comments` (`List[str] -> Dict[str, str]`, retornando os ids que o usuário NÃO pode ver) para filtrar eventos de comentários que o usuário não tem permissão para visualizar. Defina `disable_live_commenting=True` para tornar `subscribe_to_changes` uma no-op que retorna `None`.

### Problemas Comuns

1. **Erro 401 "missing-api-key"**: Certifique-se de ter definido `config.api_key = {"api_key": "YOUR_KEY"}` antes de criar a instância do DefaultApi.
2. **Classe de API errada**: Use `DefaultApi` para requisições autenticadas no servidor, `PublicApi` para requisições públicas/client-side e `ModerationApi` para requisições do painel de moderação.
3. **Erros de importação**: Certifique-se de estar importando do módulo correto:
   - Cliente de API: `from client import ...`
   - Utilitários SSO: `from sso import ...`
   - Assinaturas ao vivo: `from pubsub import ...` (requer o extra `pubsub`)