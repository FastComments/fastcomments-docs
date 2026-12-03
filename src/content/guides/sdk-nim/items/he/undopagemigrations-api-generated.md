מתוזמן עבודת אצווה שמבטלת כל העברה (migration) מעבודת migrate-pages אחת, מהחדשה לישנה. זמין למשך 90 יום.
רשומות שהשתנו מאז ההעברה נשארות ללא שינוי, כך שעריכה מאוחרת לעולם לא נדרסת.
בדקו את GET /api/v1/batch-jobs/{batchJobId} לקבלת מספרי השחזורים/הדילוגים.

## פרמטרים

| שם | סוג | נדרש | תיאור |
|------|------|----------|-------------|
| tenantId | string | כן |  |
| undoId | string | לא |  |

## תשובה

מחזיר: [`Option[QueuePageMigrationJobAPIResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_queue_page_migration_job_api_response.nim)

## דוגמה

[inline-code-attrs-start title = 'דוגמה ל-undoPageMigrations'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.undoPageMigrations(
  tenantId = "my-tenant-123",
  undoId = "migration-undo-abc456"
)

if response.isSome:
  let migrationJob = response.get()
  echo "Migration job queued: ", migrationJob
else:
  echo "Failed to undo page migrations: ", httpResponse.status
[inline-code-end]