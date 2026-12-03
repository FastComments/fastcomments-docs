Dołącz ankietę do komentarza lub ustaw pełny stan ankiety, którą już posiada.

Opcje są dopasowywane po id: opcja wysłana z id istniejącej opcji zachowuje swoje głosy (i przyjmuje nową etykietę oraz pozycję), opcja wysłana bez id jest dodawana, a istniejące opcje pominięte na liście są usuwane wraz z oddanymi na nie głosami.

Usunięcie wszystkich istniejących id opcji z ankiety, która ma głosy, powoduje usunięcie wszystkich z nich, więc wymaga to replaceVotes=true.

## Parametry

| Nazwa | Typ | Lokalizacja | Wymagany | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Tak |  |
| commentId | string | path | Tak |  |
| replaceVotes | boolean | query | Nie |  |

## Odpowiedź

Zwraca: [`SavePollResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/SavePollResponse.php)

## Przykład

[inline-code-attrs-start title = 'Przykład putPoll'; type = 'php'; isFunctional = false; inline-code-attrs-end]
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