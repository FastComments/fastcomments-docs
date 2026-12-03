Kiracının toplu işleri (içeri/dışarı aktarmalar, sayfa geçişleri...), en yeniden eskiye doğru sıralı.

## Parametreler

| Ad | Tür | Konum | Zorunlu | Açıklama |
|------|------|----------|----------|-------------|
| tenantId | string | query | Evet |  |
| type | string | query | Hayır | Yalnızca bu türdeki işler, örneğin migrate-pages. |
| status | string | query | Hayır | Yalnızca bu durumda olan işler: requested, running, success veya failed. |
| skip | integer | query | Hayır | Sayfalama için atlanacak iş sayısı. |

## Yanıt

Döndürür: [`GetBatchJobsAPIResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/GetBatchJobsAPIResponse.php)

## Örnek

[inline-code-attrs-start title = 'getBatchJobs Örneği'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// API anahtarı yetkilendirmesini yapılandır: api_key
$config = FastComments\Client\Configuration::getDefaultConfiguration()->setApiKey('x-api-key', 'YOUR_API_KEY');
// Gerekirse, API anahtarı için önek (örn. Bearer) kurmak üzere aşağıdakinin yorumunu kaldırın
// $config = FastComments\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('x-api-key', 'Bearer');


$apiInstance = new FastComments\Client\Api\DefaultApi(
    // Özel bir http istemcisi kullanmak isterseniz, `GuzzleHttp\ClientInterface` uygulayan istemcinizi iletin.
    // Bu isteğe bağlıdır, varsayılan olarak `GuzzleHttp\Client` kullanılır.
    new GuzzleHttp\Client(),
    $config
);

$tenant_id = 'tenant_id_example'; // string
$options = [
    'type' => 'type_example', // string | Yalnızca bu türdeki işler, örneğin migrate-pages.
    'status' => 'status_example', // string | Yalnızca bu durumda olan işler: requested, running, success veya failed.
    'skip' => 56, // int | Sayfalama için atlanacak iş sayısı.
];


try {
    $result = $apiInstance->getBatchJobs($tenant_id, $options);
    print_r($result);
} catch (Exception $e) {
    echo 'DefaultApi->getBatchJobs çağrılırken istisna oluştu: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]