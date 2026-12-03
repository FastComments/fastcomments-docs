Los trabajos por lotes del tenant (importaciones, exportaciones, migraciones de páginas...), los más recientes primero.

## Parámetros

| Nombre | Tipo | Ubicación | Requerido | Descripción |
|------|------|----------|----------|-------------|
| tenantId | string | query | Sí |  |
| type | string | query | No | Solo los trabajos de este tipo, por ejemplo migrate-pages. |
| status | string | query | No | Solo los trabajos con este estado: requested, running, success o failed. |
| skip | integer | query | No | Cuántos trabajos omitir, para la paginación. |

## Respuesta

Devuelve: [`GetBatchJobsAPIResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_batch_jobs_api_response.rb)

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de get_batch_jobs'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# configurar autorización
FastCommentsClient.configure do |config|
  # Configurar autorización de clave API: api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # Descomente la siguiente línea para establecer un prefijo para la clave API, p. ej. 'Bearer' (por defecto es nil)
  # config.api_key_prefix['x-api-key'] = 'Bearer'
end

api_instance = FastCommentsClient::DefaultApi.new
tenant_id = 'tenant_id_example' # String | 
opts = {
  type: 'type_example', # String | Solo los trabajos de este tipo, por ejemplo migrate-pages.
  status: 'status_example', # String | Solo los trabajos con este estado: requested, running, success o failed.
  skip: 56 # Integer | Cuántos trabajos omitir, para la paginación.
}

begin
  
  result = api_instance.get_batch_jobs(tenant_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->get_batch_jobs: #{e}"
end
[inline-code-end]