מוסיף משימת אצווה (batch job) שמבטלת כל העברה (migration) ממשימת migrate-pages אחת, החדשות ביותר תחילה. זמין למשך 90 יום.
רשומות שהשתנו מאז ההעברה נשארות ללא שינוי, כך שעריכה מאוחרת לעולם לא תידרס.
בצעו polling ל-GET /api/v1/batch-jobs/{batchJobId} כדי לקבל את מספרי השחזורים/הדילוגים.

## פרמטרים

| שם | סוג | חובה | תיאור |
|------|------|----------|-------------|
| tenant_id | String | כן |  |
| undo_id | String | כן |  |

## תשובה

מחזיר: [`QueuePageMigrationJobApiResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/queue_page_migration_job_api_response.rs)

## דוגמה

[inline-code-attrs-start title = 'דוגמת undo_page_migrations'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
async fn undo_page_migration_example(
    configuration: &configuration::Configuration,
) -> Result<(), Error> {
    let params = UndoPageMigrationsParams {
        tenant_id: String::from("acme-corp-tenant"),
        undo_id: String::from("migration-undo-2024-05-18-001"),
    };

    let response = undo_page_migrations(configuration, params).await?;
    println!("queued: {:?}", response);

    Ok(())
}
[inline-code-end]