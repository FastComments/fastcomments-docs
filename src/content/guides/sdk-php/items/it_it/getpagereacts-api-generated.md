Conteggi di reazioni personalizzati per una pagina, opzionalmente con gli utenti che hanno reagito.

## Parametri

| Nome | Tipo | Posizione | Obbligatorio | Descrizione |
|------|------|----------|----------|-------------|
| tenantId | string | query | Sì |  |
| urlId | string | query | Sì |  |
| includeUserInfo | string | query | No | "public" omette gli utenti con profili privati, "include-private" li include. |

## Risposta

Restituisce: [`GetPageReactsAPIResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/GetPageReactsAPIResponse.php)

## Esempio

[inline-code-attrs-start title = 'Esempio di getPageReacts'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configura l'autorizzazione tramite API key: api_key
$config = FastComments\Client\Configuration::getDefaultConfiguration()->setApiKey('x-api-key', 'YOUR_API_KEY');
// Decommenta qui sotto per impostare un prefisso (es. Bearer) per l'API key, se necessario
// $config = FastComments\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('x-api-key', 'Bearer');


$apiInstance = new FastComments\Client\Api\DefaultApi(
    // Se vuoi usare un client http personalizzato, passa il tuo client che implementa `GuzzleHttp\ClientInterface`.
    // Questo è opzionale, `GuzzleHttp\Client` verrà usato come predefinito.
    new GuzzleHttp\Client(),
    $config
);

$tenant_id = 'tenant_id_example'; // string
$url_id = 'url_id_example'; // string
$include_user_info = new \FastComments\Client\Model\\FastComments\Client\Model\PageReactIncludeUserInfo(); // \FastComments\Client\Model\PageReactIncludeUserInfo | \"public\" omette gli utenti con profili privati, \"include-private\" li include.


try {
    $result = $apiInstance->getPageReacts($tenant_id, $url_id, $include_user_info);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->getPageReacts: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]