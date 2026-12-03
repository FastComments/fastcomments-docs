## Parameter

| Name | Typ | Ort | Erforderlich | Beschreibung |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja | Der Tenant, für den Audit-Logs gelesen werden sollen. |
| limit | integer | query | Nein | Wie viele Logs zurückgegeben werden sollen. Maximal 10000, Standardwert 1000. |
| skip | integer | query | Nein | Wie viele Logs übersprungen werden sollen, für die Paginierung. |
| order | string | query | Nein | Sortierrichtung nach der Ereigniszeit. Standardwert ist DESC (neueste zuerst). |
| after | integer | query | Nein |  |
| before | integer | query | Nein |  |
| username | string | query | Nein | Nur Ereignisse zurückgeben, die von diesem Benutzernamen durchgeführt wurden. |
| ip | string | query | Nein | Nur Ereignisse von dieser IP-Adresse zurückgeben. |
| crudType | string | query | Nein | Nur Ereignisse dieses Typs zurückgeben: c, r, u, d oder login. |
| resourceName | string | query | Nein | Nur Ereignisse für diese Ressource zurückgeben, z. B. User oder Moderator. |
| targetId | string | query | Nein | Nur Ereignisse zurückgeben, deren betroffenes Objekt diese ID hat. |
| target | string | query | Nein | Groß-/Kleinschreibungsunabhängige Teilzeichenfolgenübereinstimmung mit dem Label des betroffenen Objekts, z. B. ein Benutzername oder eine E-Mail. |
| includeManagedTenants | boolean | query | Nein | Auch Ereignisse von Tenants zurückgeben, die dieser Tenant verwaltet. |

## Antwort

Gibt zurück: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/GetAuditLogsResponse.php)

## Beispiel

[inline-code-attrs-start title = 'getAuditLogs Beispiel'; type = 'php'; isFunctional = false; inline-code-attrs-end]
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

$tenant_id = 'tenant_id_example'; // string | Der Tenant, für den Audit-Logs gelesen werden sollen.
$options = [
    'limit' => 56, // int | Wie viele Logs zurückgegeben werden sollen. Maximal 10000, Standardwert 1000.
    'skip' => 56, // int | Wie viele Logs übersprungen werden sollen, für die Paginierung.
    'order' => new \FastComments\Client\Model\\FastComments\Client\Model\SORTDIR(), // \FastComments\Client\Model\SORTDIR | Sortierrichtung nach der Ereigniszeit. Standardwert ist DESC (neueste zuerst).
    'after' => 56, // int
    'before' => 56, // int
    'username' => 'username_example', // string | Nur Ereignisse zurückgeben, die von diesem Benutzernamen durchgeführt wurden.
    'ip' => 'ip_example', // string | Nur Ereignisse von dieser IP-Adresse zurückgeben.
    'crud_type' => 'crud_type_example', // string | Nur Ereignisse dieses Typs zurückgeben: c, r, u, d oder login.
    'resource_name' => 'resource_name_example', // string | Nur Ereignisse für diese Ressource zurückgeben, z. B. User oder Moderator.
    'target_id' => 'target_id_example', // string | Nur Ereignisse zurückgeben, deren betroffenes Objekt diese ID hat.
    'target' => 'target_example', // string | Groß-/Kleinschreibungsunabhängige Teilzeichenfolgenübereinstimmung mit dem Label des betroffenen Objekts, z. B. ein Benutzername oder eine E-Mail.
    'include_managed_tenants' => True, // bool | Auch Ereignisse von Tenants zurückgeben, die dieser Tenant verwaltet.
];


try {
    $result = $apiInstance->getAuditLogs($tenant_id, $options);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->getAuditLogs: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]