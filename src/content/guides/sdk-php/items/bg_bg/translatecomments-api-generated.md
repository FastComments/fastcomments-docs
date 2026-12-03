Превежда дадените коментари на езика на уиджета. Налично само когато съответното правило за персонализация на уиджета има Comment Translation, зададено на Automatic или Manual.

## Параметри

| Име | Тип | Местоположение | Задължителен | Описание |
|------|------|----------|----------|-------------|
| tenantId | string | path | Да |  |
| urlId | string | query | Да |  |
| sso | string | query | Не |  |
| locale | string | query | Не |  |

## Отговор

Връща: [`CommentTranslationsResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/CommentTranslationsResponse.php)

## Пример

[inline-code-attrs-start title = 'Пример за translateComments'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FastComments\Client\Api\PublicApi(
    // Ако искате да използвате собствен http клиент, подайте клиент, който имплементира `GuzzleHttp\ClientInterface`.
    // Това е по избор, `GuzzleHttp\Client` ще се използва по подразбиране.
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