עבודות האצווה של הדייר (ייבוא, ייצוא, העברות דפים...), מהחדשות לישן.

## פרמטרים

| שם | סוג | מיקום | חובה | תיאור |
|------|------|----------|----------|-------------|
| tenantId | string | query | כן |  |
| type | string | query | לא | רק עבודות מהסוג הזה, למשל migrate-pages. |
| status | string | query | לא | רק עבודות בסטטוס הזה: requested, running, success או failed. |
| skip | integer | query | לא | כמה עבודות לדלג, לצורך עימוד. |

## תגובה

מחזיר: [`GetBatchJobsAPIResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/GetBatchJobsAPIResponse.php)

## דוגמה

[inline-code-attrs-start title = 'דוגמת getBatchJobs'; type = 'php'; isFunctional = false; inline-code-attrs-end]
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
    'type' => 'type_example', // string | רק עבודות מהסוג הזה, למשל migrate-pages.
    'status' => 'status_example', // string | רק עבודות בסטטוס הזה: requested, running, success או failed.
    'skip' => 56, // int | כמה עבודות לדלג, לצורך עימוד.
];


try {
    $result = $apiInstance->getBatchJobs($tenant_id, $options);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->getBatchJobs: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]