Kullanımda olan kimlik bilgisini tanımlar: ait olduğu kiracı (tenant) ve OAuth token'ları için onu yetkilendiren kullanıcı.
Entegrasyonlar bunu bir bağlantıyı test etmek ve etiketlemek için kullanır.

## Parametreler

| Ad | Tür | Konum | Zorunlu | Açıklama |
|------|------|----------|----------|-------------|
| tenantId | string | query | Evet |  |

## Yanıt

Döndürür: [`GetMeResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/GetMeResponse.php)

## Örnek

[inline-code-attrs-start title = 'getMe Örneği'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// API key authorization yapılandır: api_key
$config = FastComments\Client\Configuration::getDefaultConfiguration()->setApiKey('x-api-key', 'YOUR_API_KEY');
// Gerekirse API key için önek (örn. Bearer) ayarlamak üzere aşağıdakinin yorumunu kaldırın
// $config = FastComments\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('x-api-key', 'Bearer');


$apiInstance = new FastComments\Client\Api\DefaultApi(
    // Özel bir http client kullanmak isterseniz, `GuzzleHttp\ClientInterface` uygulayan client'ınızı iletin.
    // Bu isteğe bağlıdır, varsayılan olarak `GuzzleHttp\Client` kullanılacaktır.
    new GuzzleHttp\Client(),
    $config
);

$tenant_id = 'tenant_id_example'; // string


try {
    $result = $apiInstance->getMe($tenant_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->getMe: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]