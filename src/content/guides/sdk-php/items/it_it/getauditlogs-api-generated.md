## Parametri

| Nome | Tipo | Posizione | Obbligatorio | Descrizione |
|------|------|----------|----------|-------------|
| tenantId | string | query | Sì | Il tenant per cui leggere i log di audit. |
| limit | integer | query | No | Quanti log restituire. Massimo 10000, predefinito 1000. |
| skip | integer | query | No | Quanti log saltare, per la paginazione. |
| order | string | query | No | Direzione di ordinamento sull'ora dell'evento. Predefinito DESC (dal più recente). |
| after | integer | query | No |  |
| before | integer | query | No |  |
| username | string | query | No | Restituire solo gli eventi eseguiti da questo nome utente. |
| ip | string | query | No | Restituire solo gli eventi da questo indirizzo IP. |
| crudType | string | query | No | Restituire solo gli eventi di questo tipo: c, r, u, d, o login. |
| resourceName | string | query | No | Restituire solo gli eventi per questa risorsa, ad es. User o Moderator. |
| targetId | string | query | No | Restituire solo gli eventi il cui oggetto interessato ha questo id. |
| target | string | query | No | Corrispondenza di sottostringa senza distinzione tra maiuscole e minuscole sull'etichetta dell'oggetto interessato, ad es. un nome utente o un'email. |
| includeManagedTenants | boolean | query | No | Restituire anche gli eventi dai tenant gestiti da questo tenant. |

## Risposta

Restituisce: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/GetAuditLogsResponse.php)

## Esempio

[inline-code-attrs-start title = 'Esempio di getAuditLogs'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configura l'autorizzazione con API key: api_key
$config = FastComments\Client\Configuration::getDefaultConfiguration()->setApiKey('x-api-key', 'YOUR_API_KEY');
// Decommenta qui sotto per impostare un prefisso (es. Bearer) per la API key, se necessario
// $config = FastComments\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('x-api-key', 'Bearer');


$apiInstance = new FastComments\Client\Api\DefaultApi(
    // Se vuoi usare un client http personalizzato, passa il tuo client che implementa `GuzzleHttp\ClientInterface`.
    // Questo è opzionale, `GuzzleHttp\Client` verrà usato come predefinito.
    new GuzzleHttp\Client(),
    $config
);

$tenant_id = 'tenant_id_example'; // string | Il tenant per cui leggere i log di audit.
$options = [
    'limit' => 56, // int | Quanti log restituire. Massimo 10000, predefinito 1000.
    'skip' => 56, // int | Quanti log saltare, per la paginazione.
    'order' => new \FastComments\Client\Model\\FastComments\Client\Model\SORTDIR(), // \FastComments\Client\Model\SORTDIR | Direzione di ordinamento sull'ora dell'evento. Predefinito DESC (dal più recente).
    'after' => 56, // int
    'before' => 56, // int
    'username' => 'username_example', // string | Restituire solo gli eventi eseguiti da questo nome utente.
    'ip' => 'ip_example', // string | Restituire solo gli eventi da questo indirizzo IP.
    'crud_type' => 'crud_type_example', // string | Restituire solo gli eventi di questo tipo: c, r, u, d, o login.
    'resource_name' => 'resource_name_example', // string | Restituire solo gli eventi per questa risorsa, ad es. User o Moderator.
    'target_id' => 'target_id_example', // string | Restituire solo gli eventi il cui oggetto interessato ha questo id.
    'target' => 'target_example', // string | Corrispondenza di sottostringa senza distinzione tra maiuscole e minuscole sull'etichetta dell'oggetto interessato, ad es. un nome utente o un'email.
    'include_managed_tenants' => True, // bool | Restituire anche gli eventi dai tenant gestiti da questo tenant.
];


try {
    $result = $apiInstance->getAuditLogs($tenant_id, $options);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->getAuditLogs: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]