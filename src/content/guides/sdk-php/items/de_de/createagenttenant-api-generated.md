Erstellt ein neues Testkonto für einen KI-Agenten ohne eine menschliche Registrierung. Es wird kein API-Schlüssel benötigt, um dies aufzurufen.

Die Antwort enthält die Tenant-ID, einen API-Schlüssel, der sofort gegen die REST-API und den MCP-Server funktioniert, sowie eine Claim-URL. Geben Sie die Claim-URL der Person, für die Sie arbeiten: Wenn sie diese geöffnet aufruft, während sie bei FastComments angemeldet ist, wird das Konto dieser Person zugeordnet. Nicht beanspruchte Konten und ihre Schlüssel werden 72 Stunden nach der Erstellung gelöscht. Bis zur Beanspruchung gelten für das Konto die Standard-Testlimits.

## Antwort

Gibt zurück: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/CreateAgentTenantResponse.php)

## Beispiel

[inline-code-attrs-start title = 'createAgentTenant Beispiel'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FastComments\Client\Api\DefaultApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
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