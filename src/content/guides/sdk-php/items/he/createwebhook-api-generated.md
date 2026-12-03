מנויה URL לאירוע תגובה (REST hook subscribe). רישום אותו URL שוב לאותו אירוע ודומיין מחזיר את המנוי הקיים. המשלוחים חתומים ב-HMAC, ראו את מדריך ה-webhooks; כותרת ה-`token` המדורגת לעולם אינה נשלחת למנויי API.

## פרמטרים

| שם | סוג | מיקום | נדרש | תיאור |
|------|------|----------|----------|-------------|
| tenantId | string | query | כן |  |

## תשובה

מחזיר: [`CreateWebhookResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/CreateWebhookResponse.php)

## דוגמה

[inline-code-attrs-start title = 'דוגמה ל-createWebhook'; type = 'php'; isFunctional = false; inline-code-attrs-end]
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