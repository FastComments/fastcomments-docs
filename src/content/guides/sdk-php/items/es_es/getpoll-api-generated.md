## Parámetros

| Nombre | Tipo | Ubicación | Requerido | Descripción |
|------|------|----------|----------|-------------|
| tenantId | string | query | Sí |  |
| commentId | string | path | Sí |  |

## Respuesta

Devuelve: [`GetPollResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/GetPollResponse.php)

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de getPoll'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configurar la autorización de clave API: api_key
$config = FastComments\Client\Configuration::getDefaultConfiguration()->setApiKey('x-api-key', 'YOUR_API_KEY');
// Descomentar a continuación para configurar el prefijo (por ejemplo, Bearer) para la clave API, si es necesario
// $config = FastComments\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('x-api-key', 'Bearer');


$apiInstance = new FastComments\Client\Api\DefaultApi(
    // Si desea usar un cliente http personalizado, pase su cliente que implemente `GuzzleHttp\ClientInterface`.
    // Esto es opcional, `GuzzleHttp\Client` se usará por defecto.
    new GuzzleHttp\Client(),
    $config
);

$tenant_id = 'tenant_id_example'; // string
$comment_id = 'comment_id_example'; // string


try {
    $result = $apiInstance->getPoll($tenant_id, $comment_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->getPoll: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]