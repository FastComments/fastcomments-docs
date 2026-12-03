## Parámetros

| Nombre | Tipo | Ubicación | Requerido | Descripción |
|------|------|----------|----------|-------------|
| tenantId | string | query | Sí | El tenant del que se leerán los registros de auditoría. |
| limit | integer | query | No | Cuántos registros devolver. Máximo 10000, por defecto 1000. |
| skip | integer | query | No | Cuántos registros omitir, para paginación. |
| order | string | query | No | Dirección de ordenación por la hora del evento. Por defecto DESC (más recientes primero). |
| after | integer | query | No |  |
| before | integer | query | No |  |
| username | string | query | No | Devolver solo los eventos realizados por este nombre de usuario. |
| ip | string | query | No | Devolver solo los eventos de esta dirección IP. |
| crudType | string | query | No | Devolver solo los eventos de este tipo: c, r, u, d o login. |
| resourceName | string | query | No | Devolver solo los eventos de este recurso, p. ej. User o Moderator. |
| targetId | string | query | No | Devolver solo los eventos cuyo objeto afectado tenga este id. |
| target | string | query | No | Coincidencia de subcadena sin distinción de mayúsculas en la etiqueta del objeto afectado, p. ej. un nombre de usuario o correo electrónico. |
| includeManagedTenants | boolean | query | No | Devolver también los eventos de los tenants que este tenant gestiona. |

## Respuesta

Devuelve: `GetAuditLogsResponse`

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de getAuditLogs'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | El tenant del que se leerán los registros de auditoría.
final limit = 56; // int | Cuántos registros devolver. Máximo 10000, por defecto 1000.
final skip = 56; // int | Cuántos registros omitir, para paginación.
final order = ; // SORTDIR | Dirección de ordenación por la hora del evento. Por defecto DESC (más recientes primero).
final after = 789; // int | 
final before = 789; // int | 
final username = username_example; // String | Devolver solo los eventos realizados por este nombre de usuario.
final ip = ip_example; // String | Devolver solo los eventos de esta dirección IP.
final crudType = crudType_example; // String | Devolver solo los eventos de este tipo: c, r, u, d o login.
final resourceName = resourceName_example; // String | Devolver solo los eventos de este recurso, p. ej. User o Moderator.
final targetId = targetId_example; // String | Devolver solo los eventos cuyo objeto afectado tenga este id.
final target = target_example; // String | Coincidencia de subcadena sin distinción de mayúsculas en la etiqueta del objeto afectado, p. ej. un nombre de usuario o correo electrónico.
final includeManagedTenants = true; // bool | Devolver también los eventos de los tenants que este tenant gestiona.

try {
    final result = api_instance.getAuditLogs(tenantId, GetAuditLogsOptions(limit: limit, skip: skip, order: order, after: after, before: before, username: username, ip: ip, crudType: crudType, resourceName: resourceName, targetId: targetId, target: target, includeManagedTenants: includeManagedTenants));
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getAuditLogs: $e\n');
}
[inline-code-end]