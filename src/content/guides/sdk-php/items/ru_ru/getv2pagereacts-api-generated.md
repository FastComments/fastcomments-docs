## Параметры

| Имя | Тип | Расположение | Обязательный | Описание |
|------|------|----------|----------|-------------|
| tenantId | string | path | Да |  |
| urlId | string | query | Да |  |
| sso | string | query | Нет |  |
| includeUserInfo | string | query | Нет | Если задано, возвращает пользователей для каждого id реакции (аватары и имена пользователей). Принимается только "public", что исключает приватные профили. |

## Ответ

Возвращает: [`GetV2PageReacts`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/GetV2PageReacts.php)

## Пример

[inline-code-attrs-start title = 'Пример getV2PageReacts'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FastComments\Client\Api\PublicApi(
    // Если вы хотите использовать собственный http-клиент, передайте клиент, реализующий `GuzzleHttp\ClientInterface`.
    // Это необязательно, по умолчанию будет использоваться `GuzzleHttp\Client`.
    new GuzzleHttp\Client()
);

$tenant_id = 'tenant_id_example'; // string
$url_id = 'url_id_example'; // string
$options = [
    'sso' => 'sso_example', // string
    'include_user_info' => new \FastComments\Client\Model\\FastComments\Client\Model\PageReactIncludeUserInfo(), // \FastComments\Client\Model\PageReactIncludeUserInfo | Если задано, возвращает пользователей для каждого id реакции (аватары и имена пользователей). Принимается только \"public\", что исключает приватные профили.
];


try {
    $result = $apiInstance->getV2PageReacts($tenant_id, $url_id, $options);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling PublicApi->getV2PageReacts: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]