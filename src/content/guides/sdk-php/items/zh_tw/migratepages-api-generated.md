將批次工作排入佇列，把留言、頁面及相關記錄從一個 urlId 或網域遷移到另一個。
"urlId" 遷移只會比對完全相同的 urlId。"domain" 遷移則會在每個 urlId 與 url 中進行尋找/取代。
輪詢 GET /api/v1/batch-jobs/{batchJobId}：完成後會包含每次遷移的結果以及 undoId。

## 參數

| 名稱 | 類型 | 位置 | 必填 | 說明 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 是 |  |

## 回應

回傳：[`QueuePageMigrationJobAPIResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/QueuePageMigrationJobAPIResponse.php)

## 範例

[inline-code-attrs-start title = 'migratePages 範例'; type = 'php'; isFunctional = false; inline-code-attrs-end]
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