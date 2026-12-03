Zadania wsadowe dzierżawy (importy, eksporty, migracje stron...), od najnowszych.

## Parametry

| Nazwa | Typ | Lokalizacja | Wymagany | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Tak |  |
| type | string | query | Nie | Tylko zadania tego typu, na przykład migrate-pages. |
| status | string | query | Nie | Tylko zadania o tym statusie: requested, running, success lub failed. |
| skip | integer | query | Nie | Ile zadań pominąć, dla stronicowania. |

## Odpowiedź

Zwraca: [`GetBatchJobsAPIResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/GetBatchJobsAPIResponse.php)

## Przykład

[inline-code-attrs-start title = 'Przykład getBatchJobs'; type = 'php'; isFunctional = false; inline-code-attrs-end]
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
    'type' => 'type_example', // string | Tylko zadania tego typu, na przykład migrate-pages.
    'status' => 'status_example', // string | Tylko zadania o tym statusie: requested, running, success lub failed.
    'skip' => 56, // int | Ile zadań pominąć, dla stronicowania.
];


try {
    $result = $apiInstance->getBatchJobs($tenant_id, $options);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->getBatchJobs: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]