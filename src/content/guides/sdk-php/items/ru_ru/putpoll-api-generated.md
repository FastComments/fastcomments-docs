Прикрепите опрос к комментарию или задайте полное состояние опроса, который уже есть у комментария.

Варианты сопоставляются по id: вариант, отправленный с id существующего варианта, сохраняет свои голоса (и получает новую метку и позицию), вариант без id добавляется, а существующие варианты, отсутствующие в списке, удаляются вместе с отданными за них голосами.

Если на опросе с голосами не оставить ни одного id существующего варианта, все они будут удалены, поэтому в этом случае требуется replaceVotes=true.

## Параметры

| Имя | Тип | Расположение | Обязательный | Описание |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да |  |
| commentId | string | path | Да |  |
| replaceVotes | boolean | query | Нет |  |

## Ответ

Возвращает: [`SavePollResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/SavePollResponse.php)

## Пример

[inline-code-attrs-start title = 'Пример putPoll'; type = 'php'; isFunctional = false; inline-code-attrs-end]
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
$comment_id = 'comment_id_example'; // string
$comment_poll_put_input = new \FastComments\Client\Model\CommentPollPutInput(); // \FastComments\Client\Model\CommentPollPutInput
$replace_votes = True; // bool


try {
    $result = $apiInstance->putPoll($tenant_id, $comment_id, $comment_poll_put_input, $replace_votes);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->putPoll: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]