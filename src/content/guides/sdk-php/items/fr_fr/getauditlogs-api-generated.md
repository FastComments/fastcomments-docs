## Paramètres

| Nom | Type | Emplacement | Requis | Description |
|------|------|----------|----------|-------------|
| tenantId | string | query | Oui | Le tenant pour lequel lire les journaux d'audit. |
| limit | integer | query | Non | Nombre de journaux à renvoyer. Maximum 10000, 1000 par défaut. |
| skip | integer | query | Non | Nombre de journaux à ignorer, pour la pagination. |
| order | string | query | Non | Sens de tri sur l'heure de l'événement. Par défaut DESC (les plus récents d'abord). |
| after | integer | query | Non |  |
| before | integer | query | Non |  |
| username | string | query | Non | Renvoyer uniquement les événements effectués par ce nom d'utilisateur. |
| ip | string | query | Non | Renvoyer uniquement les événements provenant de cette adresse IP. |
| crudType | string | query | Non | Renvoyer uniquement les événements de ce type : c, r, u, d ou login. |
| resourceName | string | query | Non | Renvoyer uniquement les événements pour cette ressource, par exemple User ou Moderator. |
| targetId | string | query | Non | Renvoyer uniquement les événements dont l'objet affecté a cet identifiant. |
| target | string | query | Non | Correspondance de sous-chaîne insensible à la casse sur le libellé de l'objet affecté, par exemple un nom d'utilisateur ou un e-mail. |
| includeManagedTenants | boolean | query | Non | Renvoyer également les événements des tenants gérés par ce tenant. |

## Réponse

Renvoie : [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/GetAuditLogsResponse.php)

## Exemple

[inline-code-attrs-start title = 'Exemple de getAuditLogs'; type = 'php'; isFunctional = false; inline-code-attrs-end]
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

$tenant_id = 'tenant_id_example'; // string | Le tenant pour lequel lire les journaux d'audit.
$options = [
    'limit' => 56, // int | Nombre de journaux à renvoyer. Maximum 10000, 1000 par défaut.
    'skip' => 56, // int | Nombre de journaux à ignorer, pour la pagination.
    'order' => new \FastComments\Client\Model\\FastComments\Client\Model\SORTDIR(), // \FastComments\Client\Model\SORTDIR | Sens de tri sur l'heure de l'événement. Par défaut DESC (les plus récents d'abord).
    'after' => 56, // int
    'before' => 56, // int
    'username' => 'username_example', // string | Renvoyer uniquement les événements effectués par ce nom d'utilisateur.
    'ip' => 'ip_example', // string | Renvoyer uniquement les événements provenant de cette adresse IP.
    'crud_type' => 'crud_type_example', // string | Renvoyer uniquement les événements de ce type : c, r, u, d ou login.
    'resource_name' => 'resource_name_example', // string | Renvoyer uniquement les événements pour cette ressource, par exemple User ou Moderator.
    'target_id' => 'target_id_example', // string | Renvoyer uniquement les événements dont l'objet affecté a cet identifiant.
    'target' => 'target_example', // string | Correspondance de sous-chaîne insensible à la casse sur le libellé de l'objet affecté, par exemple un nom d'utilisateur ou un e-mail.
    'include_managed_tenants' => True, // bool | Renvoyer également les événements des tenants gérés par ce tenant.
];


try {
    $result = $apiInstance->getAuditLogs($tenant_id, $options);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->getAuditLogs: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]