Grupni poslovi zakupca (uvozi, izvozi, migracije stranica...), od najnovijih.

## Parametri

| Ime | Tip | Lokacija | Obavezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Da |  |
| type | string | query | Ne | Samo poslovi ovog tipa, na primer migrate-pages. |
| status | string | query | Ne | Samo poslovi u ovom statusu: requested, running, success ili failed. |
| skip | integer | query | Ne | Koliko poslova preskočiti, za straničenje. |

## Odgovor

Vraća: [`GetBatchJobsAPIResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/GetBatchJobsAPIResponse.php)

## Primer

[inline-code-attrs-start title = 'getBatchJobs Primer'; type = 'php'; isFunctional = false; inline-code-attrs-end]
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
    'type' => 'type_example', // string | Samo poslovi ovog tipa, na primer migrate-pages.
    'status' => 'status_example', // string | Samo poslovi u ovom statusu: requested, running, success ili failed.
    'skip' => 56, // int | Koliko poslova preskočiti, za straničenje.
];


try {
    $result = $apiInstance->getBatchJobs($tenant_id, $options);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->getBatchJobs: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]