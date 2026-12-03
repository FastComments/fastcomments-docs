מוסיף משימת אצווה (batch job) שמעבירה תגובות, דפים ורשומות קשורות מ-urlId או דומיין אחד לאחר.
העברות מסוג "urlId" מתאימות רק ל-urlId המדויק. העברות מסוג "domain" מבצעות חיפוש/החלפה של הערך בתוך כל urlId ו-url.
יש לבצע Poll ל-GET /api/v1/batch-jobs/{batchJobId}: ברגע שהמשימה הושלמה, היא כוללת תוצאות לכל העברה ו-undoId.

## פרמטרים

| Name | Type | Required | Description |
|------|------|----------|-------------|
| tenantId | string | Yes |  |
| migrateAPIPagesData | MigrateAPIPagesData | Yes |  |

## תשובה

מחזיר: [`QueuePageMigrationJobAPIResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/QueuePageMigrationJobAPIResponse.h)

## דוגמה

[inline-code-attrs-start title = 'דוגמה ל-migratePages'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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