Crea un nuovo account di prova per un agente AI senza una registrazione umana. Non è necessaria alcuna API key per effettuare questa chiamata.

La risposta contiene l'id del tenant, una API key che funziona immediatamente con la REST API e il server MCP, e un URL di claim. Consegna l'URL di claim alla persona per cui stai lavorando: aprendolo mentre è connesso a FastComments, l'account verrà associato a lei. Gli account non rivendicati, e le loro chiavi, vengono eliminati 72 ore dopo la creazione. Fino alla rivendicazione, l'account ha i limiti standard della prova.

## Response

Returns: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/CreateAgentTenantResponse.php)

## Example

[inline-code-attrs-start title = 'Esempio di createAgentTenant'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FastComments\Client\Api\DefaultApi(
    // Se desideri usare un client http personalizzato, passa il tuo client che implementa `GuzzleHttp\ClientInterface`.
    // Questo è facoltativo, `GuzzleHttp\Client` verrà usato come predefinito.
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