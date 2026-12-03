Οι εργασίες δέσμης (batch jobs) του tenant (εισαγωγές, εξαγωγές, μετακινήσεις σελίδων...), από τις νεότερες προς τις παλαιότερες.

## Παράμετροι

| Όνομα | Τύπος | Τοποθεσία | Απαιτείται | Περιγραφή |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ναι |  |
| type | string | query | Όχι | Μόνο εργασίες αυτού του τύπου, για παράδειγμα migrate-pages. |
| status | string | query | Όχι | Μόνο εργασίες με αυτή την κατάσταση: requested, running, success ή failed. |
| skip | integer | query | Όχι | Πόσες εργασίες να παραλειφθούν, για σελιδοποίηση. |

## Απάντηση

Επιστρέφει: [`GetBatchJobsAPIResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/GetBatchJobsAPIResponse.php)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα getBatchJobs'; type = 'php'; isFunctional = false; inline-code-attrs-end]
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
$options = [
    'type' => 'type_example', // string | Μόνο εργασίες αυτού του τύπου, για παράδειγμα migrate-pages.
    'status' => 'status_example', // string | Μόνο εργασίες με αυτή την κατάσταση: requested, running, success ή failed.
    'skip' => 56, // int | Πόσες εργασίες να παραλειφθούν, για σελιδοποίηση.
];


try {
    $result = $apiInstance->getBatchJobs($tenant_id, $options);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->getBatchJobs: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]