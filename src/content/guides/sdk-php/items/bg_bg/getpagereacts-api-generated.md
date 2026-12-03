Персонализирани броячи на реакции за страница, по избор с потребителите, които са реагирали.

## Параметри

| Име | Тип | Местоположение | Задължителен | Описание |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да |  |
| urlId | string | query | Да |  |
| includeUserInfo | string | query | Не | "public" пропуска потребителите с лични профили, "include-private" ги включва. |

## Отговор

Връща: [`GetPageReactsAPIResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/GetPageReactsAPIResponse.php)

## Пример

[inline-code-attrs-start title = 'Пример за getPageReacts'; type = 'php'; isFunctional = false; inline-code-attrs-end]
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
$url_id = 'url_id_example'; // string
$include_user_info = new \FastComments\Client\Model\\FastComments\Client\Model\PageReactIncludeUserInfo(); // \FastComments\Client\Model\PageReactIncludeUserInfo | \"public\" пропуска потребителите с лични профили, \"include-private\" ги включва.


try {
    $result = $apiInstance->getPageReacts($tenant_id, $url_id, $include_user_info);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->getPageReacts: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]