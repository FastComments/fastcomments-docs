## Parameters

| Naam | Type | Locatie | Verplicht | Beschrijving |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja | De tenant waarvoor audit logs gelezen worden. |
| limit | integer | query | Nee | Hoeveel logs er teruggegeven worden. Maximaal 10000, standaard 1000. |
| skip | integer | query | Nee | Hoeveel logs er overgeslagen worden, voor paginering. |
| order | string | query | Nee | Sorteerrichting op de gebeurtenistijd. Standaard DESC (nieuwste eerst). |
| after | integer | query | Nee |  |
| before | integer | query | Nee |  |
| username | string | query | Nee | Geef alleen gebeurtenissen terug die door deze gebruikersnaam zijn uitgevoerd. |
| ip | string | query | Nee | Geef alleen gebeurtenissen terug vanaf dit IP-adres. |
| crudType | string | query | Nee | Geef alleen gebeurtenissen van dit type terug: c, r, u, d, of login. |
| resourceName | string | query | Nee | Geef alleen gebeurtenissen terug voor deze resource, bijv. User of Moderator. |
| targetId | string | query | Nee | Geef alleen gebeurtenissen terug waarvan het betreffende object deze id heeft. |
| target | string | query | Nee | Hoofdletterongevoelige substring-match op het label van het betreffende object, bijv. een gebruikersnaam of e-mailadres. |
| includeManagedTenants | boolean | query | Nee | Geef ook gebeurtenissen terug van tenants die deze tenant beheert. |

## Response

Geeft terug: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/GetAuditLogsResponse.php)

## Voorbeeld

[inline-code-attrs-start title = 'getAuditLogs Voorbeeld'; type = 'php'; isFunctional = false; inline-code-attrs-end]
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

$tenant_id = 'tenant_id_example'; // string | De tenant waarvoor audit logs gelezen worden.
$options = [
    'limit' => 56, // int | Hoeveel logs er teruggegeven worden. Maximaal 10000, standaard 1000.
    'skip' => 56, // int | Hoeveel logs er overgeslagen worden, voor paginering.
    'order' => new \FastComments\Client\Model\\FastComments\Client\Model\SORTDIR(), // \FastComments\Client\Model\SORTDIR | Sorteerrichting op de gebeurtenistijd. Standaard DESC (nieuwste eerst).
    'after' => 56, // int
    'before' => 56, // int
    'username' => 'username_example', // string | Geef alleen gebeurtenissen terug die door deze gebruikersnaam zijn uitgevoerd.
    'ip' => 'ip_example', // string | Geef alleen gebeurtenissen terug vanaf dit IP-adres.
    'crud_type' => 'crud_type_example', // string | Geef alleen gebeurtenissen van dit type terug: c, r, u, d, of login.
    'resource_name' => 'resource_name_example', // string | Geef alleen gebeurtenissen terug voor deze resource, bijv. User of Moderator.
    'target_id' => 'target_id_example', // string | Geef alleen gebeurtenissen terug waarvan het betreffende object deze id heeft.
    'target' => 'target_example', // string | Hoofdletterongevoelige substring-match op het label van het betreffende object, bijv. een gebruikersnaam of e-mailadres.
    'include_managed_tenants' => True, // bool | Geef ook gebeurtenissen terug van tenants die deze tenant beheert.
];


try {
    $result = $apiInstance->getAuditLogs($tenant_id, $options);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->getAuditLogs: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]