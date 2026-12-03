Muestra los webhooks configurados para el tenant, tanto las filas gestionadas desde el dashboard como las suscripciones de la API.

## Parámetros

| Nombre | Tipo | Ubicación | Requerido | Descripción |
|------|------|----------|----------|-------------|
| tenantId | string | query | Sí |  |
| event | string | query | No |  |
| domain | string | query | No |  |
| source | string | query | No |  |
| skip | number | query | No |  |

## Respuesta

Devuelve: [`GetWebhooksResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/GetWebhooksResponse.php)

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de getWebhooks'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: api_key
$config = FastComments\Client\Configuration::getDefaultConfiguration()->setApiKey('x-api-key', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = FastComments\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('x-api-key', 'Bearer');


$apiInstance = new FastComments\Client\Api\DefaultApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

$tenant_id = 'tenant_id_example'; // string
$options = [
    'event' => new \FastComments\Client\Model\\FastComments\Client\Model\WebhookEventName(), // \FastComments\Client\Model\WebhookEventName
    'domain' => 'domain_example', // string
    'source' => new \FastComments\Client\Model\\FastComments\Client\Model\WebhookSource(), // \FastComments\Client\Model\WebhookSource
    'skip' => 3.4, // float
];


try {
    $result = $apiInstance->getWebhooks($tenant_id, $options);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->getWebhooks: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]