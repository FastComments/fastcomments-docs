Создает новую пробную учетную запись для ИИ-агента без участия человека. Для вызова этого метода API-ключ не требуется.

Ответ содержит идентификатор tenant, API-ключ, который сразу работает с REST API и MCP-сервером, а также URL для подтверждения (claim URL). Передайте claim URL человеку, для которого вы работаете: открыв его, будучи авторизованным в FastComments, он привяжет учетную запись к нему. Неподтвержденные учетные записи и их ключи удаляются через 72 часа после создания. До подтверждения на учетную запись распространяются стандартные ограничения пробного периода.

## Параметры

| Имя | Тип | Обязательный | Описание |
|------|------|----------|-------------|
| createAgentTenantBody | CreateAgentTenantBody | Да |  |

## Ответ

Возвращает: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreateAgentTenantResponse.h)

## Пример

[inline-code-attrs-start title = 'Пример createAgentTenant'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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

> **Примечание:** Названия мутаторов/аксессоров ответа выше (например, `getTenantId`) могут отличаться в зависимости от вашего сгенерированного SDK — сверьтесь с локальным определением класса `CreateAgentTenantResponse`.
[inline-code-end]