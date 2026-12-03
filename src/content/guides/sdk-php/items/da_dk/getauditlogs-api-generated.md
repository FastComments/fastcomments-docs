## Parametre

| Navn | Type | Placering | Påkrævet | Beskrivelse |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja | Den tenant, der skal læses auditlogs for. |
| limit | integer | query | Nej | Hvor mange logs, der skal returneres. Maks. 10000, som standard 1000. |
| skip | integer | query | Nej | Hvor mange logs, der skal springes over, til paginering. |
| order | string | query | Nej | Sorteringsretning på hændelsestidspunktet. Som standard DESC (nyeste først). |
| after | integer | query | Nej |  |
| before | integer | query | Nej |  |
| username | string | query | Nej | Returnér kun hændelser udført af dette brugernavn. |
| ip | string | query | Nej | Returnér kun hændelser fra denne IP-adresse. |
| crudType | string | query | Nej | Returnér kun hændelser af denne type: c, r, u, d eller login. |
| resourceName | string | query | Nej | Returnér kun hændelser for denne ressource, f.eks. User eller Moderator. |
| targetId | string | query | Nej | Returnér kun hændelser, hvis berørte objekt har dette id. |
| target | string | query | Nej | Versal-uafhængig substring-match på det berørte objekts label, f.eks. et brugernavn eller en e-mail. |
| includeManagedTenants | boolean | query | Nej | Returnér også hændelser fra tenants, som denne tenant administrerer. |

## Svar

Returnerer: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/GetAuditLogsResponse.php)

## Eksempel

[inline-code-attrs-start title = 'getAuditLogs Eksempel'; type = 'php'; isFunctional = false; inline-code-attrs-end]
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

$tenant_id = 'tenant_id_example'; // string | Den tenant, der skal læses auditlogs for.
$options = [
    'limit' => 56, // int | Hvor mange logs, der skal returneres. Maks. 10000, som standard 1000.
    'skip' => 56, // int | Hvor mange logs, der skal springes over, til paginering.
    'order' => new \FastComments\Client\Model\\FastComments\Client\Model\SORTDIR(), // \FastComments\Client\Model\SORTDIR | Sorteringsretning på hændelsestidspunktet. Som standard DESC (nyeste først).
    'after' => 56, // int
    'before' => 56, // int
    'username' => 'username_example', // string | Returnér kun hændelser udført af dette brugernavn.
    'ip' => 'ip_example', // string | Returnér kun hændelser fra denne IP-adresse.
    'crud_type' => 'crud_type_example', // string | Returnér kun hændelser af denne type: c, r, u, d eller login.
    'resource_name' => 'resource_name_example', // string | Returnér kun hændelser for denne ressource, f.eks. User eller Moderator.
    'target_id' => 'target_id_example', // string | Returnér kun hændelser, hvis berørte objekt har dette id.
    'target' => 'target_example', // string | Versal-uafhængig substring-match på det berørte objekts label, f.eks. et brugernavn eller en e-mail.
    'include_managed_tenants' => True, // bool | Returnér også hændelser fra tenants, som denne tenant administrerer.
];


try {
    $result = $apiInstance->getAuditLogs($tenant_id, $options);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->getAuditLogs: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]