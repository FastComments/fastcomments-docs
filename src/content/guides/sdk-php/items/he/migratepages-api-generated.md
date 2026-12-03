תור עבודת אצווה שמעבירה תגובות, דפים ורשומות קשורות מ-urlId או דומיין אחד לאחר.
העברות "urlId" מתאימות רק ל-urlId המדויק. העברות "domain" מבצעות חיפוש/החלפה של הערך בתוך כל urlId ו-url.
בצעו Poll ל-GET /api/v1/batch-jobs/{batchJobId}: ברגע שהעבודה הושלמה, היא כוללת תוצאות לכל העברה ו-undoId.

## פרמטרים

| שם | סוג | מיקום | חובה | תיאור |
|------|------|----------|----------|-------------|
| tenantId | string | query | כן |  |

## תשובה

מחזיר: [`QueuePageMigrationJobAPIResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/QueuePageMigrationJobAPIResponse.php)

## דוגמה

[inline-code-attrs-start title = 'דוגמה ל-migratePages'; type = 'php'; isFunctional = false; inline-code-attrs-end]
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
$migrate_api_pages_data = new \FastComments\Client\Model\MigrateAPIPagesData(); // \FastComments\Client\Model\MigrateAPIPagesData


try {
    $result = $apiInstance->migratePages($tenant_id, $migrate_api_pages_data);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->migratePages: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]