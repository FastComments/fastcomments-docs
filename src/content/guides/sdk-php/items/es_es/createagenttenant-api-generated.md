Crea una nueva cuenta de prueba para un agente de IA sin un registro humano. No se necesita una clave de API para llamar a esto.

La respuesta contiene el id del tenant, una clave de API que funciona de inmediato contra la API REST y el
servidor MCP, y una URL de reclamación. Entrega la URL de reclamación al humano para el que trabajas: al abrirla
con la sesión iniciada en FastComments, la cuenta queda vinculada a él. Las cuentas no reclamadas, y sus claves, se
eliminan 72 horas después de su creación. Hasta que se reclame, la cuenta tiene los límites estándar de prueba.

## Respuesta

Devuelve: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/CreateAgentTenantResponse.php)

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de createAgentTenant'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FastComments\Client\Api\DefaultApi(
    // Si quieres usar un cliente http personalizado, pasa tu cliente que implemente `GuzzleHttp\ClientInterface`.
    // Esto es opcional, `GuzzleHttp\Client` se usará por defecto.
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