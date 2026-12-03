Креира нови пробни налог за AI агента без људске регистрације. Није потребан API кључ за позив овога.

Одговор садржи ID станара (tenant id), API кључ који одмах ради са REST API-јем и MCP сервером, и URL за преузимање налога (claim URL). Дајте claim URL особи за коју радите: отварање исте док је пријављен на FastComments везује налог за њу. Непреузети налози, као и њихови кључеви, бришу се 72 сата након креирања. Док се налог не преузме, он има стандардна пробна ограничења.

## Одговор

Враћа: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/CreateAgentTenantResponse.php)

## Пример

[inline-code-attrs-start title = 'createAgentTenant пример'; type = 'php'; isFunctional = false; inline-code-attrs-end]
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