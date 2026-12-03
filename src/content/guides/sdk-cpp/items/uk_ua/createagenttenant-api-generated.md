Створює новий пробний обліковий запис для AI-агента без участі людини. Для виклику не потрібен API-ключ.

Відповідь містить ідентифікатор орендаря (tenant id), API-ключ, який одразу працює з REST API та
MCP-сервером, і URL для підтвердження. Передайте URL підтвердження людині, на яку ви працюєте: якщо відкрити його,
будучи залогіненим у FastComments, обліковий запис буде прив'язано до неї. Непідтверджені облікові записи та їхні ключі
видаляються через 72 години після створення. До підтвердження обліковий запис має стандартні обмеження пробного періоду.

## Параметри

| Назва | Тип | Обов'язковий | Опис |
|------|------|----------|-------------|
| createAgentTenantBody | CreateAgentTenantBody | Так |  |

## Відповідь

Повертає: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreateAgentTenantResponse.h)

## Приклад

[inline-code-attrs-start title = 'Приклад createAgentTenant'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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

> **Примітка:** Назви мутаторів/аксесорів у відповіді вище (наприклад, `getTenantId`) можуть відрізнятися залежно від вашого згенерованого SDK — перевірте їх у локальному визначенні класу `CreateAgentTenantResponse`.
[inline-code-end]