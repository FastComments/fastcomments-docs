Στοίχεια μιας εργασίας δέσμης που αντιστρέφει κάθε μετανάστευση από μια εργασία migrate-pages, ξεκινώντας από τη νεότερη. Διαθέσιμη για 90 ημέρες.
Οι εγγραφές που έχουν αλλάξει από τη μετανάστευση μένουν ανέπαφες, ώστε μια μεταγενέστερη επεξεργασία να μην αντικαθίσταται ποτέ.
Ελέγχετε με polling το GET /api/v1/batch-jobs/{batchJobId} για τα πλήθη των επαναφερόμενων/παραλειφθέντων.

## Παράμετροι

| Όνομα | Τύπος | Απαιτείται | Περιγραφή |
|------|------|----------|-------------|
| tenant_id | String | Ναι |  |
| undo_id | String | Ναι |  |

## Απάντηση

Επιστρέφει: [`QueuePageMigrationJobApiResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/queue_page_migration_job_api_response.rs)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα undo_page_migrations'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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