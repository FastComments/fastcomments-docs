Πρόσφατα σχόλια ακριβώς στη μορφή που χρησιμοποιούν οι παραδόσεις webhook, για την κατασκευή ενσωματώσεων (για παράδειγμα δείγματα δεδομένων Zapier). Κάθε event παραδίδει το ίδιο αντικείμενο σχολίου, οπότε το `event` χρειάζεται μόνο να είναι έγκυρο.

## Παράμετροι

| Όνομα | Τύπος | Τοποθεσία | Απαιτείται | Περιγραφή |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ναι |  |
| event | string | query | Όχι |  |
| limit | number | query | Όχι |  |

## Απάντηση

Επιστρέφει: [`GetWebhookSamplePayloadsResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/GetWebhookSamplePayloadsResponse.php)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα getWebhookSamplePayloads'; type = 'php'; isFunctional = false; inline-code-attrs-end]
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
    'event' => new \FastComments\Client\Model\\FastComments\Client\Model\WebhookEventName(), // \FastComments\Client\Model\WebhookEventName
    'limit' => 3.4, // float
];


try {
    $result = $apiInstance->getWebhookSamplePayloads($tenant_id, $options);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->getWebhookSamplePayloads: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]