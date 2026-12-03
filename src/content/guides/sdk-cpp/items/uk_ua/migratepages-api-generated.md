Створює пакетне завдання, яке переміщує коментарі, сторінки та пов'язані записи з одного urlId або домену на інший.
Міграції "urlId" збігаються лише з точним urlId. Міграції "domain" виконують пошук/заміну значення в кожному urlId та url.
Опитуйте GET /api/v1/batch-jobs/{batchJobId}: коли завдання завершиться, воно міститиме результати кожної міграції та undoId.

## Параметри

| Назва | Тип | Обов'язковий | Опис |
|------|------|----------|-------------|
| tenantId | string | Так |  |
| migrateAPIPagesData | MigrateAPIPagesData | Так |  |

## Відповідь

Повертає: [`QueuePageMigrationJobAPIResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/QueuePageMigrationJobAPIResponse.h)

## Приклад

[inline-code-attrs-start title = 'Приклад migratePages'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = U("my-tenant-123");

auto migrateData = std::make_shared<MigrateAPIPagesData>();
migrateData->setPages({ U("https://example.com/blog/post-1"), U("https://example.com/blog/post-2") });
migrateData->setUrlId(U("url-id-9876"));

api->migratePages(tenantId, migrateData)
    .then([](std::shared_ptr<QueuePageMigrationJobAPIResponse> response) {
        if (response->getStatus() == U("success")) {
            std::wcout << U("Migration job queued") << std::endl;
        } else {
            std::wcerr << U("Failed to queue migration job") << std::endl;
        }
    })
    .wait();
[inline-code-end]