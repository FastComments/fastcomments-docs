ספירות תגובות מותאמות אישית עבור דף, אופציונלית עם המשתמשים שהגיבו.

## פרמטרים

| Name | Type | Location | Required | Description |
|------|------|----------|----------|-------------|
| tenantId | string | query | Yes |  |
| urlId | string | query | Yes |  |
| includeUserInfo | string | query | No | "public" מדליג על משתמשים עם פרופילים פרטיים, "include-private" כולל אותם. |

## תגובה

מחזיר: [`GetPageReactsAPIResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/GetPageReactsAPIResponse.php)

## דוגמה

[inline-code-attrs-start title = 'דוגמת getPageReacts'; type = 'php'; isFunctional = false; inline-code-attrs-end]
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
$url_id = 'url_id_example'; // string
$include_user_info = new \FastComments\Client\Model\\FastComments\Client\Model\PageReactIncludeUserInfo(); // \FastComments\Client\Model\PageReactIncludeUserInfo | \"public\" מדליג על משתמשים עם פרופילים פרטיים, \"include-private\" כולל אותם.


try {
    $result = $apiInstance->getPageReacts($tenant_id, $url_id, $include_user_info);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->getPageReacts: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]