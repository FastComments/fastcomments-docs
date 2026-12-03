Перекладає вказані коментарі мовою віджета. Доступно лише тоді, коли у відповідному правилі налаштування віджета параметр Comment Translation встановлено в Automatic або Manual.

## Параметри

| Назва | Тип | Розташування | Обовʼязковий | Опис |
|------|------|----------|----------|-------------|
| tenantId | string | path | Так |  |
| urlId | string | query | Так |  |
| sso | string | query | Ні |  |
| locale | string | query | Ні |  |

## Відповідь

Повертає: [`CommentTranslationsResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/CommentTranslationsResponse.php)

## Приклад

[inline-code-attrs-start title = 'Приклад translateComments'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FastComments\Client\Api\PublicApi(
    // Якщо хочете використовувати власний http-клієнт, передайте свій клієнт, який реалізує `GuzzleHttp\ClientInterface`.
    // Це необовʼязково, за замовчуванням буде використано `GuzzleHttp\Client`.
    new GuzzleHttp\Client()
);

$tenant_id = 'tenant_id_example'; // string
$url_id = 'url_id_example'; // string
$comment_translations_request = new \FastComments\Client\Model\CommentTranslationsRequest(); // \FastComments\Client\Model\CommentTranslationsRequest
$options = [
    'sso' => 'sso_example', // string
    'locale' => 'locale_example', // string
];


try {
    $result = $apiInstance->translateComments($tenant_id, $url_id, $comment_translations_request, $options);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling PublicApi->translateComments: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]