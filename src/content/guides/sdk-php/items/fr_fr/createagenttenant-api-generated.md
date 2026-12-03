Crée un nouveau compte d'essai pour un agent IA sans inscription humaine. Aucune clé API n'est nécessaire pour appeler ceci.

La réponse contient l'identifiant du tenant, une clé API qui fonctionne immédiatement avec l'API REST et le
serveur MCP, ainsi qu'une URL de revendication. Donnez l'URL de revendication à l'humain pour lequel vous travaillez : l'ouvrir
tout en étant connecté à FastComments rattache le compte à cette personne. Les comptes non revendiqués, ainsi que leurs clés, sont
supprimés 72 heures après leur création. Tant que le compte n'est pas revendiqué, il est soumis aux limites standard de l'essai.

## Réponse

Retourne : [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/CreateAgentTenantResponse.php)

## Exemple

[inline-code-attrs-start title = 'Exemple createAgentTenant'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FastComments\Client\Api\DefaultApi(
    // Si vous souhaitez utiliser un client http personnalisé, passez votre client qui implémente `GuzzleHttp\ClientInterface`.
    // Ceci est optionnel, `GuzzleHttp\Client` sera utilisé par défaut.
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