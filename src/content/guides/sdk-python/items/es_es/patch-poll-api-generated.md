Edita una encuesta en su lugar, manteniendo sus recuentos: cambia la pregunta, renombra una opción, ciérrala o reábrela,
o cambia quién puede ver los votantes. Las opciones se identifican por id - para añadir, eliminar o reordenarlas, envía la lista completa con PUT.

## Parámetros

| Nombre | Tipo | Ubicación | Requerido | Descripción |
|------|------|----------|----------|-------------|
| tenantId | string | query | Sí |  |
| commentId | string | path | Sí |  |

## Respuesta

Devuelve: [`SavePollResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/save_poll_response.py)

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de patch_poll'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.models.comment_poll_patch import CommentPollPatch
from client.models.save_poll_response import SavePollResponse
from client.rest import ApiException
from pprint import pprint

# Definir el host es opcional y por defecto es https://fastcomments.com
# Consulta configuration.py para ver la lista de todos los parámetros de configuración soportados.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# El cliente debe configurar los parámetros de autenticación y autorización
# de acuerdo con la política de seguridad del servidor de la API.
# A continuación se proporcionan ejemplos para cada método de autenticación; usa el
# ejemplo que se ajuste a tu caso de uso.

# Configurar la autorización mediante clave de API: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# Descomenta lo siguiente para configurar un prefijo (p. ej. Bearer) para la clave de API, si es necesario
# configuration.api_key_prefix['api_key'] = 'Bearer'

# Introduce un contexto con una instancia del cliente de la API
with client.ApiClient(configuration) as api_client:
    # Crea una instancia de la clase de la API
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    comment_id = 'comment_id_example' # str | 
    comment_poll_patch = client.CommentPollPatch() # CommentPollPatch | 

    try:
        api_response = api_instance.patch_poll(tenant_id, comment_id, comment_poll_patch)
        print("The response of DefaultApi->patch_poll:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->patch_poll: %s\n" % e)
[inline-code-end]