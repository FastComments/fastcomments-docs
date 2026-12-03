Bearbeiten Sie eine Umfrage direkt an Ort und Stelle, wobei die Stimmen erhalten bleiben: Ändern Sie die Frage, benennen Sie eine Option um, schließen oder öffnen Sie sie erneut,
oder ändern Sie, wer die Wähler sehen darf. Optionen werden über die id adressiert – um sie hinzuzufügen, zu entfernen oder neu anzuordnen, übergeben Sie die vollständige Liste per PUT.

## Parameter

| Name | Typ | Ort | Erforderlich | Beschreibung |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja |  |
| commentId | string | path | Ja |  |

## Antwort

Gibt zurück: [`SavePollResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/SavePollResponse.php)

## Beispiel

[inline-code-attrs-start title = 'patchPoll Beispiel'; type = 'php'; isFunctional = false; inline-code-attrs-end]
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