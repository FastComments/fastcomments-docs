Недавние комментарии в точно таком же виде, в каком они используются при доставке вебхуков, для построения интеграций (например, примеры данных для Zapier). Каждое событие доставляет один и тот же объект комментария, поэтому `event` должен быть только валидным.

## Параметры

| Имя | Тип | Расположение | Обязательный | Описание |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да |  |
| event | string | query | Нет |  |
| limit | number | query | Нет |  |

## Ответ

Возвращает: [`GetWebhookSamplePayloadsResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/GetWebhookSamplePayloadsResponse.php)

## Пример

[inline-code-attrs-start title = 'Пример getWebhookSamplePayloads'; type = 'php'; isFunctional = false; inline-code-attrs-end]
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