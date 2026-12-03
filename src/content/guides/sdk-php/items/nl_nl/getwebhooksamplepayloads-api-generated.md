Recente reacties in exact dezelfde vorm als webhook-leveringen gebruiken, handig voor het bouwen van integraties (bijvoorbeeld Zapier
voorbeeldgegevens). Elk event levert hetzelfde commentaarobject, dus `event` hoeft alleen maar geldig te zijn.

## Parameters

| Naam | Type | Locatie | Verplicht | Beschrijving |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja |  |
| event | string | query | Nee |  |
| limit | number | query | Nee |  |

## Response

Geeft terug: [`GetWebhookSamplePayloadsResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/GetWebhookSamplePayloadsResponse.php)

## Voorbeeld

[inline-code-attrs-start title = 'getWebhookSamplePayloads Voorbeeld'; type = 'php'; isFunctional = false; inline-code-attrs-end]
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
    'limit' => 3.4, // float
];


try {
    $result = $apiInstance->getWebhookSamplePayloads($tenant_id, $options);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->getWebhookSamplePayloads: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]