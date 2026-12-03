Στην ουρά ένα batch job που αντιστρέφει κάθε migration από μία εργασία migrate-pages, ξεκινώντας από τα νεότερα. Διαθέσιμο για 90 ημέρες.
Οι εγγραφές που έχουν αλλάξει από τότε της migration μένουν ανέγγιχτες, ώστε μια μεταγενέστερη επεξεργασία να μην αντικαθίσταται ποτέ.
Κάντε poll στο GET /api/v1/batch-jobs/{batchJobId} για τα πλήθη των επαναφερόμενων/παραλειπόμενων.

## Παράμετροι

| Όνομα | Τύπος | Απαιτείται | Περιγραφή |
|------|------|----------|-------------|
| tenantId | string | Ναι |  |
| undoId | string | Όχι |  |

## Απάντηση

Επιστρέφει: [`Option[QueuePageMigrationJobAPIResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_queue_page_migration_job_api_response.nim)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα undoPageMigrations'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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