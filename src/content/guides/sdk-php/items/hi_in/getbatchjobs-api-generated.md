टेनेंट के बैच जॉब (इंपोर्ट, एक्सपोर्ट, पेज माइग्रेशन...), नवीनतम पहले।

## पैरामीटर

| नाम | प्रकार | स्थान | आवश्यक | विवरण |
|------|------|----------|----------|-------------|
| tenantId | string | query | हाँ |  |
| type | string | query | नहीं | केवल इस प्रकार के जॉब, उदाहरण के लिए migrate-pages। |
| status | string | query | नहीं | केवल इस स्थिति में जॉब: requested, running, success या failed। |
| skip | integer | query | नहीं | पेजिंग के लिए कितने जॉब छोड़ने हैं। |

## प्रतिक्रिया

रिटर्न करता है: [`GetBatchJobsAPIResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/GetBatchJobsAPIResponse.php)

## उदाहरण

[inline-code-attrs-start title = 'getBatchJobs उदाहरण'; type = 'php'; isFunctional = false; inline-code-attrs-end]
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
    'type' => 'type_example', // string | केवल इस प्रकार के जॉब, उदाहरण के लिए migrate-pages।
    'status' => 'status_example', // string | केवल इस स्थिति में जॉब: requested, running, success या failed।
    'skip' => 56, // int | पेजिंग के लिए कितने जॉब छोड़ने हैं।
];


try {
    $result = $apiInstance->getBatchJobs($tenant_id, $options);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->getBatchJobs: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]