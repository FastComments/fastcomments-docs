מוסיף משימת אצווה (batch job) שמבטלת כל העברה (migration) מתוך משימת migrate-pages אחת, החדשות ביותר ראשונות. זמין למשך 90 יום.
רשומות שהשתנו מאז ההעברה נשארות ללא שינוי, כך שעריכה מאוחרת לעולם לא נדרסת.
בדקו את GET /api/v1/batch-jobs/{batchJobId} לקבלת מספרי השחזורים/הדילוגים.

## פרמטרים

| שם | סוג | חובה | תיאור |
|------|------|----------|-------------|
| tenantId | string | כן |  |
| undoId | string | כן |  |

## תשובה

מחזיר: [`QueuePageMigrationJobAPIResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/QueuePageMigrationJobAPIResponse.h)

## דוגמה

[inline-code-attrs-start title = 'דוגמה ל-undoPageMigrations'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = U("my-tenant-123");
utility::string_t undoId = U("migration-undo-5f4d3c2b1a");

api->undoPageMigrations(tenantId, undoId)
    .then([](std::shared_ptr<QueuePageMigrationJobAPIResponse> response) {
        if (response->getStatus() == U("success")) {
            std::wcout << U("Undo migration job queued") << std::endl;
        } else {
            std::wcout << U("Failed to queue undo job") << std::endl;
        }
    })
    .wait();
[inline-code-end]