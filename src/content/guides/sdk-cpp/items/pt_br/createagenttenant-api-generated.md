Cria uma nova conta de teste para um agente de IA sem cadastro humano. Não é necessária uma chave de API para chamar este endpoint.

A resposta contém o id do tenant, uma chave de API que funciona imediatamente contra a REST API e o
servidor MCP, e uma URL de reivindicação (claim URL). Entregue a URL de reivindicação à pessoa para quem você está trabalhando: ao abri-la
estando autenticado no FastComments, a conta é vinculada a ela. Contas não reivindicadas, e suas chaves, são
excluídas 72 horas após a criação. Até serem reivindicadas, as contas possuem os limites padrão de teste.

## Parâmetros

| Nome | Tipo | Obrigatório | Descrição |
|------|------|----------|-------------|
| createAgentTenantBody | CreateAgentTenantBody | Sim |  |

## Resposta

Retorna: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreateAgentTenantResponse.h)

## Exemplo

[inline-code-attrs-start title = 'Exemplo de createAgentTenant'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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

> **Observação:** Os nomes dos mutators/accessors da resposta acima (ex. `getTenantId`) podem variar dependendo do seu SDK gerado — verifique na definição local da classe `CreateAgentTenantResponse`.
[inline-code-end]