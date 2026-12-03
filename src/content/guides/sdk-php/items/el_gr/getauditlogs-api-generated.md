## Παράμετροι

| Όνομα | Τύπος | Τοποθεσία | Απαιτείται | Περιγραφή |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ναι | Ο tenant για τον οποίο θα διαβαστούν τα audit logs. |
| limit | integer | query | Όχι | Πόσα logs να επιστραφούν. Μέγιστο 10000, προεπιλογή 1000. |
| skip | integer | query | Όχι | Πόσα logs να παραλειφθούν, για σελιδοποίηση. |
| order | string | query | Όχι | Κατεύθυνση ταξινόμησης κατά τον χρόνο του γεγονότος. Προεπιλογή DESC (νεότερα πρώτα). |
| after | integer | query | Όχι |  |
| before | integer | query | Όχι |  |
| username | string | query | Όχι | Επιστρέφει μόνο γεγονότα που εκτελέστηκαν από αυτό το username. |
| ip | string | query | Όχι | Επιστρέφει μόνο γεγονότα από αυτή τη διεύθυνση IP. |
| crudType | string | query | Όχι | Επιστρέφει μόνο γεγονότα αυτού του τύπου: c, r, u, d ή login. |
| resourceName | string | query | Όχι | Επιστρέφει μόνο γεγονότα για αυτόν τον πόρο, π.χ. User ή Moderator. |
| targetId | string | query | Όχι | Επιστρέφει μόνο γεγονότα των οποίων το επηρρεασμένο αντικείμενο έχει αυτό το id. |
| target | string | query | Όχι | Ανεξάρτητη από πεζά/κεφαλαία αντιστοίχιση υποσυμβολοσειράς στην ετικέτα του επηρρεασμένου αντικειμένου, π.χ. username ή email. |
| includeManagedTenants | boolean | query | Όχι | Επιστρέφει επίσης γεγονότα από tenants που διαχειρίζεται αυτός ο tenant. |

## Απάντηση

Επιστρέφει: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/GetAuditLogsResponse.php)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα getAuditLogs'; type = 'php'; isFunctional = false; inline-code-attrs-end]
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

$tenant_id = 'tenant_id_example'; // string | Ο tenant για τον οποίο θα διαβαστούν τα audit logs.
$options = [
    'limit' => 56, // int | Πόσα logs να επιστραφούν. Μέγιστο 10000, προεπιλογή 1000.
    'skip' => 56, // int | Πόσα logs να παραλειφθούν, για σελιδοποίηση.
    'order' => new \FastComments\Client\Model\\FastComments\Client\Model\SORTDIR(), // \FastComments\Client\Model\SORTDIR | Κατεύθυνση ταξινόμησης κατά τον χρόνο του γεγονότος. Προεπιλογή DESC (νεότερα πρώτα).
    'after' => 56, // int
    'before' => 56, // int
    'username' => 'username_example', // string | Επιστρέφει μόνο γεγονότα που εκτελέστηκαν από αυτό το username.
    'ip' => 'ip_example', // string | Επιστρέφει μόνο γεγονότα από αυτή τη διεύθυνση IP.
    'crud_type' => 'crud_type_example', // string | Επιστρέφει μόνο γεγονότα αυτού του τύπου: c, r, u, d ή login.
    'resource_name' => 'resource_name_example', // string | Επιστρέφει μόνο γεγονότα για αυτόν τον πόρο, π.χ. User ή Moderator.
    'target_id' => 'target_id_example', // string | Επιστρέφει μόνο γεγονότα των οποίων το επηρρεασμένο αντικείμενο έχει αυτό το id.
    'target' => 'target_example', // string | Ανεξάρτητη από πεζά/κεφαλαία αντιστοίχιση υποσυμβολοσειράς στην ετικέτα του επηρρεασμένου αντικειμένου, π.χ. username ή email.
    'include_managed_tenants' => True, // bool | Επιστρέφει επίσης γεγονότα από tenants που διαχειρίζεται αυτός ο tenant.
];


try {
    $result = $apiInstance->getAuditLogs($tenant_id, $options);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->getAuditLogs: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]