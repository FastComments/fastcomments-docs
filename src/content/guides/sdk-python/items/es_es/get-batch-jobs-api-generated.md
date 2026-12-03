Los trabajos por lotes del tenant (importaciones, exportaciones, migraciones de páginas...), los más recientes primero.

## Parámetros

| Nombre | Tipo | Ubicación | Requerido | Descripción |
|------|------|----------|----------|-------------|
| tenantId | string | query | Sí |  |
| type | string | query | No | Solo los trabajos de este tipo, por ejemplo migrate-pages. |
| status | string | query | No | Solo los trabajos con este estado: requested, running, success o failed. |
| skip | integer | query | No | Cuántos trabajos omitir, para paginación. |

## Respuesta

Devuelve: [`GetBatchJobsAPIResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_batch_jobs_api_response.py)

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de get_batch_jobs'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.api.default_api import GetBatchJobsOptions
from client.models.get_batch_jobs_api_response import GetBatchJobsAPIResponse
from client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://fastcomments.com
# See configuration.py for a list of all supported configuration parameters.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_key'] = 'Bearer'

# Enter a context with an instance of the API client
with client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    type = 'type_example' # str | Solo los trabajos de este tipo, por ejemplo migrate-pages. (optional)
    status = 'status_example' # str | Solo los trabajos con este estado: requested, running, success o failed. (optional)
    skip = 56 # int | Cuántos trabajos omitir, para paginación. (optional)

    try:
        api_response = api_instance.get_batch_jobs(tenant_id, GetBatchJobsOptions(type=type, status=status, skip=skip))
        print("The response of DefaultApi->get_batch_jobs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->get_batch_jobs: %s\n" % e)
[inline-code-end]