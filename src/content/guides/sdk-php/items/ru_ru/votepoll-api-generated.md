## Параметры

| Имя | Тип | Расположение | Обязательный | Описание |
|------|------|----------|----------|-------------|
| tenantId | string | path | Да |  |
| commentId | string | path | Да |  |
| urlId | string | query | Нет |  |
| broadcastId | string | query | Нет |  |
| sso | string | query | Нет |  |

## Ответ

Возвращает: [`VotePollResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/VotePollResponse.php)

## Пример

[inline-code-attrs-start title = 'Пример votePoll'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FastComments\Client\Api\PublicApi(
    // Если вы хотите использовать собственный http-клиент, передайте клиент, реализующий `GuzzleHttp\ClientInterface`.
    // Это необязательно, по умолчанию будет использоваться `GuzzleHttp\Client`.
    new GuzzleHttp\Client()
);

$tenant_id = 'tenant_id_example'; // string
$comment_id = 'comment_id_example'; // string
$vote_poll_body = new \FastComments\Client\Model\VotePollBody(); // \FastComments\Client\Model\VotePollBody
$options = [
    'url_id' => 'url_id_example', // string
    'broadcast_id' => 'broadcast_id_example', // string
    'sso' => 'sso_example', // string
];


try {
    $result = $apiInstance->votePoll($tenant_id, $comment_id, $vote_poll_body, $options);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling PublicApi->votePoll: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]