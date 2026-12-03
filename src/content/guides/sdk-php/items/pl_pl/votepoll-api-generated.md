## Parametry

| Nazwa | Typ | Lokalizacja | Wymagany | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | path | Tak |  |
| commentId | string | path | Tak |  |
| urlId | string | query | Nie |  |
| broadcastId | string | query | Nie |  |
| sso | string | query | Nie |  |

## Odpowiedź

Zwraca: [`VotePollResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/VotePollResponse.php)

## Przykład

[inline-code-attrs-start title = 'Przykład votePoll'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FastComments\Client\Api\PublicApi(
    // Jeśli chcesz użyć niestandardowego klienta http, przekaż swój klient implementujący `GuzzleHttp\ClientInterface`.
    // To opcjonalne, domyślnie zostanie użyty `GuzzleHttp\Client`.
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