Modifica un sondaggio sul posto, mantenendo i suoi conteggi: cambia la domanda, rinomina un'opzione, chiudilo o riaprilo,
o cambia chi può vedere gli elettori. Le opzioni sono identificate tramite id - per aggiungerle, rimuoverle o riordinarle, invia in PUT l'elenco completo.

## Parametri

| Nome | Tipo | Posizione | Obbligatorio | Descrizione |
|------|------|----------|----------|-------------|
| tenantId | string | query | Sì |  |
| commentId | string | path | Sì |  |

## Risposta

Restituisce: [`SavePollResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/SavePollResponse.php)

## Esempio

[inline-code-attrs-start title = 'Esempio di patchPoll'; type = 'php'; isFunctional = false; inline-code-attrs-end]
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
$comment_poll_patch = new \FastComments\Client\Model\CommentPollPatch(); // \FastComments\Client\Model\CommentPollPatch


try {
    $result = $apiInstance->patchPoll($tenant_id, $comment_id, $comment_poll_patch);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->patchPoll: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]