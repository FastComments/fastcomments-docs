## Параметри

| Име | Тип | Местоположение | Задължителен | Описание |
|------|------|----------|----------|-------------|
| tenantId | string | path | Да |  |
| urlId | string | query | Да |  |
| sso | string | query | Не |  |
| includeUserInfo | string | query | Не | Когато е зададено, връща потребителите за всеки react id (аватари и потребителски имена). Приема се само "public", което пропуска личните профили. |

## Отговор

Връща: [`GetV2PageReacts`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/GetV2PageReacts.php)

## Пример

[inline-code-attrs-start title = 'Пример за getV2PageReacts'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FastComments\Client\Api\PublicApi(
    // Ако искате да използвате персонализиран http клиент, подайте свой клиент, който имплементира `GuzzleHttp\ClientInterface`.
    // Това е по избор, `GuzzleHttp\Client` ще се използва по подразбиране.
    new GuzzleHttp\Client()
);

$tenant_id = 'tenant_id_example'; // string
$url_id = 'url_id_example'; // string
$options = [
    'sso' => 'sso_example', // string
    'include_user_info' => new \FastComments\Client\Model\\FastComments\Client\Model\PageReactIncludeUserInfo(), // \FastComments\Client\Model\PageReactIncludeUserInfo | Когато е зададено, връща потребителите за всеки react id (аватари и потребителски имена). Приема се само \"public\", което пропуска личните профили.
];


try {
    $result = $apiInstance->getV2PageReacts($tenant_id, $url_id, $options);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling PublicApi->getV2PageReacts: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]