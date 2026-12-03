Креира нови пробни налог за AI агента без људске регистрације. Није потребан API кључ за позив овог позива.

Одговор садржи ID станара (tenant id), API кључ који одмах ради са REST API-јем и MCP сервером, као и URL за преузимање налога (claim URL). Дајте claim URL особи за коју радите: отварање тог URL-а док је пријављен на FastComments везује налог за њу. Непреузети налоги, заједно са својим кључевима, бришу се 72 сата након креирања. Док се налог не преузме, он има стандардна ограничења пробног периода.

## Параметри

| Назив | Тип | Обавезно | Опис |
|------|------|----------|-------------|
| createAgentTenantBody | CreateAgentTenantBody | Да |  |

## Одговор

Враћа: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreateAgentTenantResponse.h)

## Пример

[inline-code-attrs-start title = 'createAgentTenant пример'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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

> **Напомена:** Називи мутатора/акцесора у одговору изнад (нпр. `getTenantId`) могу да се разликују у зависности од вашег генерисаног SDK-а — проверите их у локалној дефиницији класе `CreateAgentTenantResponse`.
[inline-code-end]