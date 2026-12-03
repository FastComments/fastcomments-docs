Chi ha votato per quale opzione. I sondaggi anonimi non rispondono mai; i sondaggi riservati agli amministratori rispondono solo per un amministratore o un moderatore.

## Parametri

| Nome | Tipo | Posizione | Obbligatorio | Descrizione |
|------|------|-----------|--------------|-------------|
| tenantId | string | path | Sì |  |
| commentId | string | path | Sì |  |
| urlId | string | query | No |  |
| page | integer | query | No |  |
| search | string | query | No |  |
| sso | string | query | No |  |

## Risposta

Restituisce: [`GetPollVoterNamesSuccessResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/GetPollVoterNamesSuccessResponse.php)

## Esempio

[inline-code-attrs-start title = 'Esempio di getPollVoters'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FastComments\Client\Api\PublicApi(
    // Se desideri utilizzare un client http personalizzato, passa il tuo client che implementa `GuzzleHttp\ClientInterface`.
    // Questo è facoltativo, `GuzzleHttp\Client` verrà usato come predefinito.
    new GuzzleHttp\Client()
);

$tenant_id = 'tenant_id_example'; // string
$comment_id = 'comment_id_example'; // string
$options = [
    'url_id' => 'url_id_example', // string
    'page' => 56, // int
    'search' => 'search_example', // string
    'sso' => 'sso_example', // string
];


try {
    $result = $apiInstance->getPollVoters($tenant_id, $comment_id, $options);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling PublicApi->getPollVoters: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]