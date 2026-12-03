Maakt een nieuw proefaccount aan voor een AI-agent zonder menselijke registratie. Er is geen API-sleutel nodig om dit aan te roepen.

Het antwoord bevat de tenant id, een API-sleutel die direct werkt tegen de REST API en de
MCP-server, en een claim-URL. Geef de claim-URL aan de mens voor wie je werkt: door deze te openen
terwijl je bent ingelogd bij FastComments wordt het account aan die persoon gekoppeld. Niet-geclaimde accounts, en hun sleutels, worden
72 uur na aanmaak verwijderd. Tot het geclaimd is, gelden voor het account de standaard proeflimieten.

## Response

Retourneert: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/CreateAgentTenantResponse.php)

## Voorbeeld

[inline-code-attrs-start title = 'createAgentTenant Voorbeeld'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FastComments\Client\Api\DefaultApi(
    // Als je een aangepaste http client wilt gebruiken, geef dan je client door die `GuzzleHttp\ClientInterface` implementeert.
    // Dit is optioneel, `GuzzleHttp\Client` wordt standaard gebruikt.
    new GuzzleHttp\Client()
);

$create_agent_tenant_body = new \FastComments\Client\Model\CreateAgentTenantBody(); // \FastComments\Client\Model\CreateAgentTenantBody


try {
    $result = $apiInstance->createAgentTenant($create_agent_tenant_body);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->createAgentTenant: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]