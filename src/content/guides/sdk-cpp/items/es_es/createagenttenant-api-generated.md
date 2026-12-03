Crea una nueva cuenta de prueba para un agente de IA sin registro humano. No se necesita ninguna clave de API para llamar a esto.

La respuesta contiene el id del tenant, una clave de API que funciona inmediatamente contra la API REST y el
servidor MCP, y una URL de reclamación. Entrega la URL de reclamación al humano para el que trabajas: al abrirla
con la sesión iniciada en FastComments, la cuenta queda vinculada a él. Las cuentas no reclamadas, junto con sus claves,
se eliminan 72 horas después de su creación. Hasta que sea reclamada, la cuenta tiene los límites estándar de prueba.

## Parámetros

| Nombre | Tipo | Requerido | Descripción |
|------|------|----------|-------------|
| createAgentTenantBody | CreateAgentTenantBody | Sí |  |

## Respuesta

Devuelve: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreateAgentTenantResponse.h)

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de createAgentTenant'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
auto body = std::make_shared<CreateAgentTenantBody>();
body->setName(u"Acme Support Team");
body->setDomain(u"support.acme.com");
body->setEmail(u"agent@acme.com");

api->createAgentTenant(body).then([](std::shared_ptr<CreateAgentTenantResponse> result) {
    if (result->getTenantId()) {
        std::wcout << u"Tenant created: " << result->getTenantId().get() << std::endl;
    }
}).wait();
```

> **Nota:** Los nombres de los mutadores/accessors de la respuesta anteriores (por ejemplo, `getTenantId`) pueden variar según el SDK generado — por favor, verifica contra tu definición local de la clase `CreateAgentTenantResponse`.
[inline-code-end]