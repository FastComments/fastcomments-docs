Numero di like per una pagina, opzionalmente con gli utenti che hanno messo like.

## Parametri

| Nome | Tipo | Posizione | Obbligatorio | Descrizione |
|------|------|----------|----------|-------------|
| tenantId | string | query | Sì |  |
| urlId | string | query | Sì |  |
| includeUserInfo | string | query | No | "public" esclude gli utenti con profili privati, "include-private" li include. |

## Risposta

Restituisce: [`GetPageLikesAPIResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/GetPageLikesAPIResponse.php)

## Esempio

[inline-code-attrs-start title = 'Esempio di getPageLikes'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configura l'autorizzazione tramite API key: api_key
$config = FastComments\Client\Configuration::getDefaultConfiguration()->setApiKey('x-api-key', 'YOUR_API_KEY');
// Decommenta qui sotto per impostare un prefisso (es. Bearer) per la API key, se necessario
// $config = FastComments\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('x-api-key', 'Bearer');


$apiInstance = new FastComments\Client\Api\DefaultApi(
    // Se vuoi usare un client http personalizzato, passa il tuo client che implementa `GuzzleHttp\ClientInterface`.
    // Questo è facoltativo, `GuzzleHttp\Client` verrà usato come predefinito.
    new GuzzleHttp\Client(),
    $config
);

$tenant_id = 'tenant_id_example'; // string
$url_id = 'url_id_example'; // string
$include_user_info = new \FastComments\Client\Model\\FastComments\Client\Model\PageReactIncludeUserInfo(); // \FastComments\Client\Model\PageReactIncludeUserInfo | \"public\" esclude gli utenti con profili privati, \"include-private\" li include.


try {
    $result = $apiInstance->getPageLikes($tenant_id, $url_id, $include_user_info);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->getPageLikes: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]