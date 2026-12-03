## Parámetros

| Nombre | Tipo | Ubicación | Requerido | Descripción |
|------|------|----------|----------|-------------|
| tenantId | string | query | Sí | El tenant del que se leerán los registros de auditoría. |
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

Devuelve: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/GetAuditLogsResponse.php)

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de getAuditLogs'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: api_key
$config = FastComments\Client\Configuration::getDefaultConfiguration()->setApiKey('x-api-key', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = FastComments\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('x-api-key', 'Bearer');


$apiInstance = new FastComments\Client\Api\DefaultApi(
    // Si quieres usar un cliente http personalizado, pasa tu cliente que implemente `GuzzleHttp\ClientInterface`.
    // Esto es opcional, se usará `GuzzleHttp\Client` por defecto.
    new GuzzleHttp\Client(),
    $config
);

$tenant_id = 'tenant_id_example'; // string | El tenant del que se leerán los registros de auditoría.
$options = [
    'limit' => 56, // int | Cuántos registros devolver. Máximo 10000, por defecto 1000.
    'skip' => 56, // int | Cuántos registros omitir, para paginación.
    'order' => new \FastComments\Client\Model\\FastComments\Client\Model\SORTDIR(), // \FastComments\Client\Model\SORTDIR | Dirección de ordenación por la hora del evento. Por defecto DESC (más recientes primero).
    'after' => 56, // int
    'before' => 56, // int
    'username' => 'username_example', // string | Devolver solo eventos realizados por este nombre de usuario.
    'ip' => 'ip_example', // string | Devolver solo eventos de esta dirección IP.
    'crud_type' => 'crud_type_example', // string | Devolver solo eventos de este tipo: c, r, u, d o login.
    'resource_name' => 'resource_name_example', // string | Devolver solo eventos para este recurso, p. ej. User o Moderator.
    'target_id' => 'target_id_example', // string | Devolver solo eventos cuyo objeto afectado tenga este id.
    'target' => 'target_example', // string | Coincidencia de subcadena sin distinción de mayúsculas en la etiqueta del objeto afectado, p. ej. un nombre de usuario o correo electrónico.
    'include_managed_tenants' => True, // bool | Devolver también eventos de los tenants que este tenant gestiona.
];


try {
    $result = $apiInstance->getAuditLogs($tenant_id, $options);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->getAuditLogs: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]