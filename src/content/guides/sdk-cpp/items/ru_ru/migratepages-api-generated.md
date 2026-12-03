Ставит в очередь пакетное задание, которое переносит комментарии, страницы и связанные записи с одного urlId или домена на другой.
Миграция "urlId" сопоставляет только точный urlId. Миграция "domain" выполняет поиск/замену значения внутри каждого urlId и url.
Опрашивайте GET /api/v1/batch-jobs/{batchJobId}: после завершения он содержит результаты по каждой миграции и undoId.

## Параметры

| Имя | Тип | Обязательный | Описание |
|------|------|----------|-------------|
| tenantId | string | Да |  |
| migrateAPIPagesData | MigrateAPIPagesData | Да |  |

## Ответ

Возвращает: [`QueuePageMigrationJobAPIResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/QueuePageMigrationJobAPIResponse.h)

## Пример

[inline-code-attrs-start title = 'Пример migratePages'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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