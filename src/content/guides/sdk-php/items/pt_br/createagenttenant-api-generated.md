Cria uma nova conta de teste para um agente de IA sem cadastro humano. Não é necessária uma chave de API para chamar este endpoint.

A resposta contém o id do tenant, uma chave de API que funciona imediatamente contra a API REST e o
servidor MCP, e uma URL de reivindicação (claim URL). Entregue a URL de reivindicação à pessoa para quem você está trabalhando: ao abri-la
estando autenticado no FastComments, a conta é vinculada a ela. Contas não reivindicadas, e suas chaves, são
excluídas 72 horas após a criação. Até ser reivindicada, a conta possui os limites padrão de teste.

## Resposta

Retorna: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/CreateAgentTenantResponse.php)

## Exemplo

[inline-code-attrs-start title = 'Exemplo de createAgentTenant'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FastComments\Client\Api\DefaultApi(
    // Se quiser usar um cliente http personalizado, passe o seu cliente que implementa `GuzzleHttp\ClientInterface`.
    // Isso é opcional, `GuzzleHttp\Client` será usado como padrão.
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