Пакетните задачи на наемателя (импорти, експорти, миграции на страници...), най-новите първо.

## Параметри

| Име | Тип | Местоположение | Задължителен | Описание |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да |  |
| type | string | query | Не | Само задачи от този тип, например migrate-pages. |
| status | string | query | Не | Само задачи в това състояние: requested, running, success или failed. |
| skip | integer | query | Не | Колко задачи да бъдат пропуснати, за пагинация. |

## Отговор

Връща: [`GetBatchJobsAPIResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/GetBatchJobsAPIResponse.php)

## Пример

[inline-code-attrs-start title = 'Пример за getBatchJobs'; type = 'php'; isFunctional = false; inline-code-attrs-end]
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
    'type' => 'type_example', // string | Само задачи от този тип, например migrate-pages.
    'status' => 'status_example', // string | Само задачи в това състояние: requested, running, success или failed.
    'skip' => 56, // int | Колко задачи да бъдат пропуснати, за пагинация.
];


try {
    $result = $apiInstance->getBatchJobs($tenant_id, $options);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->getBatchJobs: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]