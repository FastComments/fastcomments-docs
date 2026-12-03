किसी URL को एक कमेंट इवेंट (REST hook subscribe) के लिए सब्सक्राइब करता है। उसी URL को उसी इवेंट और डोमेन के लिए दोबारा सब्सक्राइब करने पर मौजूदा सब्सक्रिप्शन वापस आती है। डिलीवरी HMAC साइन की जाती हैं, webhooks गाइड देखें; लेगेसी `token` हेडर API सब्सक्रिप्शन को कभी नहीं भेजा जाता।

## पैरामीटर

| नाम | प्रकार | स्थान | आवश्यक | विवरण |
|------|------|----------|----------|-------------|
| tenantId | string | query | हाँ |  |

## प्रतिक्रिया

रिटर्न करता है: [`CreateWebhookResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/CreateWebhookResponse.php)

## उदाहरण

[inline-code-attrs-start title = 'createWebhook उदाहरण'; type = 'php'; isFunctional = false; inline-code-attrs-end]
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
$create_webhook_params = new \FastComments\Client\Model\CreateWebhookParams(); // \FastComments\Client\Model\CreateWebhookParams


try {
    $result = $apiInstance->createWebhook($tenant_id, $create_webhook_params);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->createWebhook: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]