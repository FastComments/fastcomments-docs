Кількість лайків для сторінки, опціонально з користувачами, які її лайкнули.

## Параметри

| Назва | Тип | Розташування | Обов'язково | Опис |
|------|------|----------|----------|-------------|
| tenantId | string | query | Так |  |
| urlId | string | query | Так |  |
| includeUserInfo | string | query | Ні | "public" виключає користувачів з приватними профілями, "include-private" включає їх. |

## Відповідь

Повертає: [`GetPageLikesAPIResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/GetPageLikesAPIResponse.php)

## Приклад

[inline-code-attrs-start title = 'Приклад getPageLikes'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Налаштування авторизації за API-ключем: api_key
$config = FastComments\Client\Configuration::getDefaultConfiguration()->setApiKey('x-api-key', 'YOUR_API_KEY');
// Розкоментуйте нижче, щоб налаштувати префікс (наприклад, Bearer) для API-ключа, якщо потрібно
// $config = FastComments\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('x-api-key', 'Bearer');


$apiInstance = new FastComments\Client\Api\DefaultApi(
    // Якщо хочете використовувати власний http-клієнт, передайте свій клієнт, який реалізує `GuzzleHttp\ClientInterface`.
    // Це необов'язково, за замовчуванням буде використано `GuzzleHttp\Client`.
    new GuzzleHttp\Client(),
    $config
);

$tenant_id = 'tenant_id_example'; // string
$url_id = 'url_id_example'; // string
$include_user_info = new \FastComments\Client\Model\\FastComments\Client\Model\PageReactIncludeUserInfo(); // \FastComments\Client\Model\PageReactIncludeUserInfo | \"public\" виключає користувачів з приватними профілями, \"include-private\" включає їх.


try {
    $result = $apiInstance->getPageLikes($tenant_id, $url_id, $include_user_info);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->getPageLikes: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]