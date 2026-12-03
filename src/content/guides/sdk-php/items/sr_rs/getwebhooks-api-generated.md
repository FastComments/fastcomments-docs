Наводи вебхукове конфигурисане за закупца (tenant), како редове управљане са контролне табле тако и API претплате.

## Параметри

| Назив | Тип | Локација | Обавезно | Опис |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да |  |
| event | string | query | Не |  |
| domain | string | query | Не |  |
| source | string | query | Не |  |
| skip | number | query | Не |  |

## Одговор

Враћа: [`GetWebhooksResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/GetWebhooksResponse.php)

## Пример

[inline-code-attrs-start title = 'getWebhooks пример'; type = 'php'; isFunctional = false; inline-code-attrs-end]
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