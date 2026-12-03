### Uso de APIs autenticadas (DefaultApi)

**Importante:** Debe configurar su clave API en la Configuration antes de realizar solicitudes autenticadas. Si no lo hace, las solicitudes fallarán con un error 401.

```python
from client import ApiClient, Configuration, DefaultApi
from client.models import CreateAPISSOUserData

# Crear y configurar el cliente de la API
config = Configuration()
config.host = "https://fastcomments.com"

# REQUERIDO: Establezca su clave API (obténgala desde su panel de FastComments)
config.api_key = {"api_key": "YOUR_API_KEY_HERE"}

# Crear la instancia de la API con el cliente configurado
api_client = ApiClient(configuration=config)
api = DefaultApi(api_client)

# Ahora puede realizar llamadas autenticadas a la API
try:
    # Ejemplo: Añadir un usuario SSO
    user_data = CreateAPISSOUserData(
        id="user-123",
        email="user@example.com",
        display_name="John Doe"
    )

    response = api.add_sso_user("YOUR_TENANT_ID", user_data)
    print(f"User created: {response}")

except Exception as e:
    print(f"Error: {e}")
    # Errores comunes:
    # - 401: La clave API falta o no es válida
    # - 400: La validación de la solicitud falló
```

### Uso de APIs públicas (PublicApi)

Los endpoints públicos no requieren autenticación:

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

### Uso del panel de moderación (ModerationApi)

La `ModerationApi` alimenta el panel del moderador. Los métodos se llaman en nombre de un moderador pasando un token `sso`:

```python
from client import ApiClient, Configuration, ModerationApi
from client.api.moderation_api import GetCountOptions

config = Configuration()
config.host = "https://fastcomments.com"

api_client = ApiClient(configuration=config)
moderation_api = ModerationApi(api_client)

try:
    # Contar los comentarios pendientes de moderación
    response = moderation_api.get_count(GetCountOptions(sso="SSO_TOKEN"))
    print(response)
except Exception as e:
    print(f"Error: {e}")
```

### Uso de SSO (Single Sign-On)

El SDK incluye utilidades para generar tokens SSO seguros:

```python
from sso import FastCommentsSSO, SecureSSOUserData

# Crear los datos del usuario (id, email y username son obligatorios)
user_data = SecureSSOUserData(
    id="user-123",
    email="user@example.com",
    username="johndoe",
    avatar="https://example.com/avatar.jpg"
)

# Firmarlo con su secreto de API (HMAC-SHA256)
sso = FastCommentsSSO.new_secure("YOUR_API_SECRET", user_data)

# Generar el token SSO para pasarlo al widget o a una llamada de la API
sso_token = sso.create_token()

# Use este token en su frontend o páselo a las llamadas de la API
print(f"SSO Token: {sso_token}")
```

Para SSO simple (menos seguro, para pruebas):

```python
from sso import FastCommentsSSO, SimpleSSOUserData

user_data = SimpleSSOUserData(
    username="johndoe",
    email="user@example.com"
)

sso = FastCommentsSSO.new_simple(user_data)
sso_token = sso.create_token()
```

### Suscripciones en vivo (PubSub)

El módulo `pubsub` le permite suscribirse a eventos de comentarios en tiempo real (nuevos comentarios, votos, ediciones, notificaciones, etc.) a través de un WebSocket, reflejando el `LiveEventSubscriber` del SDK de Java de FastComments. Requiere el extra `pubsub`, que añade un cliente WebSocket sobre el cliente de API generado:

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
    user_id_ws="a-unique-presence-id",  # p. ej. un UUID para esta sesión
    handle_live_event=handle_live_event,
    on_connection_status_change=lambda connected, last_event_time: print(
        f"connected={connected}"
    ),
    region=None,  # establézcalo en "eu" para la región de la UE
)

# ...más tarde, cuando ya no desee recibir actualizaciones:
result.close()
```

El suscriptor ejecuta la conexión en un hilo daemon en segundo plano, se reconecta de forma transparente con jitter y obtiene cualquier evento perdido durante la desconexión desde el endpoint del registro de eventos al reconectar. Pase un callback opcional `can_see_comments` (`List[str] -> Dict[str, str]`, que devuelve los ids que el usuario NO puede ver) para filtrar los eventos de comentarios que el usuario no tiene permitido ver. Establezca `disable_live_commenting=True` para que `subscribe_to_changes` sea una operación nula que devuelve `None`.

### Problemas comunes

1. **Error 401 "missing-api-key"**: Asegúrese de haber establecido `config.api_key = {"api_key": "YOUR_KEY"}` antes de crear la instancia de DefaultApi.
2. **Clase de API incorrecta**: Use `DefaultApi` para solicitudes autenticadas del lado del servidor, `PublicApi` para solicitudes públicas/del lado del cliente, y `ModerationApi` para solicitudes del panel del moderador.
3. **Errores de importación**: Asegúrese de importar desde el módulo correcto:
   - Cliente de API: `from client import ...`
   - Utilidades SSO: `from sso import ...`
   - Suscripciones en vivo: `from pubsub import ...` (necesita el extra `pubsub`)