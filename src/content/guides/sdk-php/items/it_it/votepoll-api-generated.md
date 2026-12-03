## Parametri

| Nome | Tipo | Posizione | Obbligatorio | Descrizione |
|------|------|----------|----------|-------------|
| tenantId | string | path | Sì |  |
| commentId | string | path | Sì |  |
| urlId | string | query | No |  |
| broadcastId | string | query | No |  |
| sso | string | query | No |  |

## Risposta

Restituisce: [`VotePollResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/VotePollResponse.php)

## Esempio

[inline-code-attrs-start title = 'Esempio di votePoll'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FastComments\Client\Api\PublicApi(
    // Se vuoi usare un client http personalizzato, passa il tuo client che implementa `GuzzleHttp\ClientInterface`.
    // Questo è facoltativo, `GuzzleHttp\Client` verrà usato come predefinito.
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