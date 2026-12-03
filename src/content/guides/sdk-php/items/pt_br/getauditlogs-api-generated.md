## Parâmetros

| Nome | Tipo | Local | Obrigatório | Descrição |
|------|------|----------|----------|-------------|
| tenantId | string | query | Sim | O tenant para o qual ler os logs de auditoria. |
| limit | integer | query | Não | Quantos logs retornar. Máximo 10000, padrão 1000. |
| skip | integer | query | Não | Quantos logs pular, para paginação. |
| order | string | query | Não | Direção de ordenação pelo horário do evento. Padrão DESC (mais recentes primeiro). |
| after | integer | query | Não |  |
| before | integer | query | Não |  |
| username | string | query | Não | Retornar apenas eventos realizados por este nome de usuário. |
| ip | string | query | Não | Retornar apenas eventos deste endereço IP. |
| crudType | string | query | Não | Retornar apenas eventos deste tipo: c, r, u, d ou login. |
| resourceName | string | query | Não | Retornar apenas eventos deste recurso, ex.: User ou Moderator. |
| targetId | string | query | Não | Retornar apenas eventos cujo objeto afetado tenha este id. |
| target | string | query | Não | Correspondência de substring sem diferenciar maiúsculas/minúsculas no rótulo do objeto afetado, ex.: um nome de usuário ou email. |
| includeManagedTenants | boolean | query | Não | Também retornar eventos dos tenants gerenciados por este tenant. |

## Resposta

Retorna: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/GetAuditLogsResponse.php)

## Exemplo

[inline-code-attrs-start title = 'Exemplo de getAuditLogs'; type = 'php'; isFunctional = false; inline-code-attrs-end]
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

$tenant_id = 'tenant_id_example'; // string | O tenant para o qual ler os logs de auditoria.
$options = [
    'limit' => 56, // int | Quantos logs retornar. Máximo 10000, padrão 1000.
    'skip' => 56, // int | Quantos logs pular, para paginação.
    'order' => new \FastComments\Client\Model\\FastComments\Client\Model\SORTDIR(), // \FastComments\Client\Model\SORTDIR | Direção de ordenação pelo horário do evento. Padrão DESC (mais recentes primeiro).
    'after' => 56, // int
    'before' => 56, // int
    'username' => 'username_example', // string | Retornar apenas eventos realizados por este nome de usuário.
    'ip' => 'ip_example', // string | Retornar apenas eventos deste endereço IP.
    'crud_type' => 'crud_type_example', // string | Retornar apenas eventos deste tipo: c, r, u, d ou login.
    'resource_name' => 'resource_name_example', // string | Retornar apenas eventos deste recurso, ex.: User ou Moderator.
    'target_id' => 'target_id_example', // string | Retornar apenas eventos cujo objeto afetado tenha este id.
    'target' => 'target_example', // string | Correspondência de substring sem diferenciar maiúsculas/minúsculas no rótulo do objeto afetado, ex.: um nome de usuário ou email.
    'include_managed_tenants' => True, // bool | Também retornar eventos dos tenants gerenciados por este tenant.
];


try {
    $result = $apiInstance->getAuditLogs($tenant_id, $options);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->getAuditLogs: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]