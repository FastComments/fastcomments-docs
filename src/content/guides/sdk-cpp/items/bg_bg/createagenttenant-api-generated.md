Създава нов пробен акаунт за AI агент без човешка регистрация. Не е необходим API ключ за извикването му.

Отговорът съдържа tenant id, API ключ, който работи веднага срещу REST API и
MCP сървъра, и claim URL. Дайте claim URL на човека, за когото работите: като го отвори, докато е
влязъл в FastComments, акаунтът се прикачва към него. Непотъвърдени акаунти, заедно с техните ключове,
се изтриват 72 часа след създаването. До потвърждението акаунтът има стандартните пробни ограничения.

## Параметри

| Име | Тип | Задължителен | Описание |
|------|------|----------|-------------|
| createAgentTenantBody | CreateAgentTenantBody | Да |  |

## Отговор

Връща: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreateAgentTenantResponse.h)

## Пример

[inline-code-attrs-start title = 'Пример за createAgentTenant'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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

> **Забележка:** Имената на мутаторите/аксесорите в отговора по-горе (напр. `getTenantId`) може да се различават в зависимост от вашия генериран SDK — моля, проверете срещу локалната дефиниция на класа `CreateAgentTenantResponse`.
[inline-code-end]