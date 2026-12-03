## פרמטרים

| שם | סוג | מיקום | חובה | תיאור |
|------|------|----------|----------|-------------|
| tenantId | string | query | כן | הטננט שעבורו ייקראו יומני ביקורת. |
| limit | integer | query | לא | כמה יומנים להחזיר. מקסימום 10000, ברירת מחדל 1000. |
| skip | integer | query | לא | כמה יומנים לדלג עליהם, לצורך עימוד. |
| order | string | query | לא | כיוון המיון לפי זמן האירוע. ברירת מחדל DESC (החדש ביותר ראשון). |
| after | integer | query | לא |  |
| before | integer | query | לא |  |
| username | string | query | לא | להחזיר רק אירועים שבוצעו על ידי שם משתמש זה. |
| ip | string | query | לא | להחזיר רק אירועים מכתובת IP זו. |
| crudType | string | query | לא | להחזיר רק אירועים מהסוג הזה: c, r, u, d או login. |
| resourceName | string | query | לא | להחזיר רק אירועים עבור משאב זה, למשל User או Moderator. |
| targetId | string | query | לא | להחזיר רק אירועים שהאובייקט המושפע שלהם מכיל מזהה זה. |
| target | string | query | לא | התאמת תת-מחרוזת ללא תלות ברישיות על התווית של האובייקט המושפע, למשל שם משתמש או אימייל. |
| includeManagedTenants | boolean | query | לא | להחזיר גם אירועים מטננטים שטננט זה מנהל. |

## תגובה

מחזיר: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/GetAuditLogsResponse.php)

## דוגמה

[inline-code-attrs-start title = 'דוגמה ל-getAuditLogs'; type = 'php'; isFunctional = false; inline-code-attrs-end]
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

$tenant_id = 'tenant_id_example'; // string | הטננט שעבורו ייקראו יומני ביקורת.
$options = [
    'limit' => 56, // int | כמה יומנים להחזיר. מקסימום 10000, ברירת מחדל 1000.
    'skip' => 56, // int | כמה יומנים לדלג עליהם, לצורך עימוד.
    'order' => new \FastComments\Client\Model\\FastComments\Client\Model\SORTDIR(), // \FastComments\Client\Model\SORTDIR | כיוון המיון לפי זמן האירוע. ברירת מחדל DESC (החדש ביותר ראשון).
    'after' => 56, // int
    'before' => 56, // int
    'username' => 'username_example', // string | להחזיר רק אירועים שבוצעו על ידי שם משתמש זה.
    'ip' => 'ip_example', // string | להחזיר רק אירועים מכתובת IP זו.
    'crud_type' => 'crud_type_example', // string | להחזיר רק אירועים מהסוג הזה: c, r, u, d או login.
    'resource_name' => 'resource_name_example', // string | להחזיר רק אירועים עבור משאב זה, למשל User או Moderator.
    'target_id' => 'target_id_example', // string | להחזיר רק אירועים שהאובייקט המושפע שלהם מכיל מזהה זה.
    'target' => 'target_example', // string | התאמת תת-מחרוזת ללא תלות ברישיות על התווית של האובייקט המושפע, למשל שם משתמש או אימייל.
    'include_managed_tenants' => True, // bool | להחזיר גם אירועים מטננטים שטננט זה מנהל.
];


try {
    $result = $apiInstance->getAuditLogs($tenant_id, $options);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->getAuditLogs: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]