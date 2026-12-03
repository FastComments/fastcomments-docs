## Parámetros

| Nombre | Tipo | Ubicación | Requerido | Descripción |
|------|------|----------|----------|-------------|
| tenantId | string | query | Sí | El tenant para el que se leerán los registros de auditoría. |
| limit | integer | query | No | Cuántos registros devolver. Máximo 10000, por defecto 1000. |
| skip | integer | query | No | Cuántos registros omitir, para paginación. |
| order | string | query | No | Dirección de ordenación por la hora del evento. Por defecto DESC (más recientes primero). |
| after | integer | query | No |  |
| before | integer | query | No |  |
| username | string | query | No | Devolver solo eventos realizados por este nombre de usuario. |
| ip | string | query | No | Devolver solo eventos de esta dirección IP. |
| crudType | string | query | No | Devolver solo eventos de este tipo: c, r, u, d o login. |
| resourceName | string | query | No | Devolver solo eventos para este recurso, p. ej. User o Moderator. |
| targetId | string | query | No | Devolver solo eventos cuyo objeto afectado tenga este id. |
| target | string | query | No | Coincidencia de subcadena sin distinción de mayúsculas en la etiqueta del objeto afectado, p. ej. un nombre de usuario o correo electrónico. |
| includeManagedTenants | boolean | query | No | Devolver también eventos de los tenants que este tenant gestiona. |

## Respuesta

Devuelve: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_audit_logs_response.rb)

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de get_audit_logs'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# configurar autorización
FastCommentsClient.configure do |config|
  # Configurar autorización de clave API: api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # Descomentar la siguiente línea para establecer un prefijo para la clave API, p. ej. 'Bearer' (por defecto nil)
  # config.api_key_prefix['x-api-key'] = 'Bearer'
end

api_instance = FastCommentsClient::DefaultApi.new
tenant_id = 'tenant_id_example' # String | El tenant para el que se leerán los registros de auditoría.
opts = {
  limit: 56, # Integer | Cuántos registros devolver. Máximo 10000, por defecto 1000.
  skip: 56, # Integer | Cuántos registros omitir, para paginación.
  order: FastCommentsClient::SORTDIR::ASC, # SORTDIR | Dirección de ordenación por la hora del evento. Por defecto DESC (más recientes primero).
  after: 789, # Integer | 
  before: 789, # Integer | 
  username: 'username_example', # String | Devolver solo eventos realizados por este nombre de usuario.
  ip: 'ip_example', # String | Devolver solo eventos de esta dirección IP.
  crud_type: 'crud_type_example', # String | Devolver solo eventos de este tipo: c, r, u, d o login.
  resource_name: 'resource_name_example', # String | Devolver solo eventos para este recurso, p. ej. User o Moderator.
  target_id: 'target_id_example', # String | Devolver solo eventos cuyo objeto afectado tenga este id.
  target: 'target_example', # String | Coincidencia de subcadena sin distinción de mayúsculas en la etiqueta del objeto afectado, p. ej. un nombre de usuario o correo electrónico.
  include_managed_tenants: true # Boolean | Devolver también eventos de los tenants que este tenant gestiona.
}

begin
  
  result = api_instance.get_audit_logs(tenant_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->get_audit_logs: #{e}"
end
[inline-code-end]