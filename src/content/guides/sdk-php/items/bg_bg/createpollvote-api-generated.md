Запишете глас в анкета или преместете съществуващ глас към друга опция. Един гласащ има най-много един глас на
анкета, така че повторно извикване за същия гласащ премества гласа му, вместо да добавя нов.

Това спазва настройките за анкети на сайта: ако гласуването е разрешено само за влезли потребители, глас с
само anonUserId се отхвърля, а анонимните гласове са ограничени по скорост на IP на анкета.

## Параметри

| Име | Тип | Местоположение | Задължителен | Описание |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да |  |

## Отговор

Връща: [`CreatePollVoteResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/CreatePollVoteResponse.php)

## Пример

[inline-code-attrs-start title = 'Пример за createPollVote'; type = 'php'; isFunctional = false; inline-code-attrs-end]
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
$create_poll_vote_body = new \FastComments\Client\Model\CreatePollVoteBody(); // \FastComments\Client\Model\CreatePollVoteBody


try {
    $result = $apiInstance->createPollVote($tenant_id, $create_poll_vote_body);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->createPollVote: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]