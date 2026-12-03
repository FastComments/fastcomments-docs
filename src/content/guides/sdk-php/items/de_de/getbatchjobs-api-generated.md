Die Batch-Jobs des Tenants (Importe, Exporte, Seitenmigrationen...), neueste zuerst.

## Parameter

| Name | Typ | Ort | Erforderlich | Beschreibung |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja |  |
| type | string | query | Nein | Nur Jobs dieses Typs, zum Beispiel migrate-pages. |
| status | string | query | Nein | Nur Jobs mit diesem Status: requested, running, success oder failed. |
| skip | integer | query | Nein | Wie viele Jobs übersprungen werden sollen, für die Paginierung. |

## Antwort

Gibt zurück: [`GetBatchJobsAPIResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/GetBatchJobsAPIResponse.php)

## Beispiel

[inline-code-attrs-start title = 'getBatchJobs Beispiel'; type = 'php'; isFunctional = false; inline-code-attrs-end]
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
    'type' => 'type_example', // string | Nur Jobs dieses Typs, zum Beispiel migrate-pages.
    'status' => 'status_example', // string | Nur Jobs mit diesem Status: requested, running, success oder failed.
    'skip' => 56, // int | Wie viele Jobs übersprungen werden sollen, für die Paginierung.
];


try {
    $result = $apiInstance->getBatchJobs($tenant_id, $options);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->getBatchJobs: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]