Προσθέτει στην ουρά μια εργασία δέσμης που μεταφέρει σχόλια, σελίδες και σχετικά αρχεία από ένα urlId ή domain σε άλλο.
Οι μετακινήσεις "urlId" ταιριάζουν μόνο το ακριβές urlId. Οι μετακινήσεις "domain" αντικαθιστούν την τιμή μέσα σε κάθε urlId και url.
Κάντε polling στο GET /api/v1/batch-jobs/{batchJobId}: όταν ολοκληρωθεί, περιέχει αποτελέσματα ανά μετακίνηση και ένα undoId.

## Παράμετροι

| Όνομα | Τύπος | Απαιτείται | Περιγραφή |
|------|------|----------|-------------|
| tenantId | string | Ναι |  |
| migrateAPIPagesData | MigrateAPIPagesData | Ναι |  |

## Απάντηση

Επιστρέφει: [`QueuePageMigrationJobAPIResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/QueuePageMigrationJobAPIResponse.h)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα migratePages'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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