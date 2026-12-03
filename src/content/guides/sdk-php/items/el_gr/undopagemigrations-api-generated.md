Θεωρεί σε εργασία δέσμης που αντιστρέφει κάθε μετανάστευση από μία εργασία migrate-pages, ξεκινώντας από τη νεότερη. Διαθέσιμη για 90 ημέρες.
Οι εγγραφές που άλλαξαν μετά τη μετανάστευση δεν επηρεάζονται, ώστε μια μεταγενέστερη επεξεργασία να μην αντικαθίσταται ποτέ.
Κάντε poll στο GET /api/v1/batch-jobs/{batchJobId} για τα πλήθη των επαναφερόμενων/παραλειπόμενων.

## Παράμετροι

| Όνομα | Τύπος | Τοποθεσία | Απαιτείται | Περιγραφή |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ναι |  |
| undoId | string | path | Ναι |  |

## Απάντηση

Επιστρέφει: [`QueuePageMigrationJobAPIResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/QueuePageMigrationJobAPIResponse.php)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα undoPageMigrations'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: api_key
$config = FastComments\Client\Configuration::getDefaultConfiguration()->setApiKey('x-api-key', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = FastComments\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('x-api-key', 'Bearer');


$apiInstance = new FastComments\Client\Api\DefaultApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

$tenant_id = 'tenant_id_example'; // string
$undo_id = 'undo_id_example'; // string


try {
    $result = $apiInstance->undoPageMigrations($tenant_id, $undo_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->undoPageMigrations: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]