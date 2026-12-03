Поставя на опашка пакетна задача, която премества коментари, страници и свързани записи от един urlId или домейн към друг.
Миграциите по "urlId" съвпадат само с точния urlId. Миграциите по "domain" търсят/заместват стойността във всеки urlId и url.
Анкетирайте GET /api/v1/batch-jobs/{batchJobId}: когато приключи, съдържа резултати за всяка миграция и undoId.

## Параметри

| Име | Тип | Задължителен | Описание |
|------|------|----------|-------------|
| tenantId | string | Да |  |
| migrateAPIPagesData | MigrateAPIPagesData | Да |  |

## Отговор

Връща: [`QueuePageMigrationJobAPIResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/QueuePageMigrationJobAPIResponse.h)

## Пример

[inline-code-attrs-start title = 'Пример за migratePages'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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