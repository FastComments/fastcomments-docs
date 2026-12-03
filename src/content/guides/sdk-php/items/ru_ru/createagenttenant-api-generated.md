Создаёт новую пробную учётную запись для ИИ-агента без участия человека. Для вызова этого метода API-ключ не требуется.

Ответ содержит идентификатор тенанта, API-ключ, который сразу работает с REST API и MCP-сервером, а также URL для привязки (claim URL). Передайте этот URL человеку, для которого вы работаете: открыв его, будучи авторизованным в FastComments, он привяжет учётную запись к себе. Непривязанные учётные записи и их ключи удаляются через 72 часа после создания. До привязки на учётную запись действуют стандартные ограничения пробного периода.

## Ответ

Возвращает: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/CreateAgentTenantResponse.php)

## Пример

[inline-code-attrs-start title = 'Пример createAgentTenant'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FastComments\Client\Api\DefaultApi(
    // Если вы хотите использовать собственный http-клиент, передайте свой клиент, реализующий `GuzzleHttp\ClientInterface`.
    // Это необязательно, по умолчанию будет использоваться `GuzzleHttp\Client`.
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