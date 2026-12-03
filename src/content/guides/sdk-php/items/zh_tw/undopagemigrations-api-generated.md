將批次工作排入佇列，以最新到最舊的順序反轉某個 migrate-pages 工作的每一次遷移。可用期限為 90 天。
遷移後有變更的記錄不會被更動，因此之後的編輯永遠不會被覆寫。
請輪詢 GET /api/v1/batch-jobs/{batchJobId} 以取得已還原/已略過的數量。

## 參數

| 名稱 | 類型 | 位置 | 必填 | 說明 |
|------|------|------|------|------|
| tenantId | string | query | 是 |  |
| undoId | string | path | 是 |  |

## 回應

回傳：[`QueuePageMigrationJobAPIResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/QueuePageMigrationJobAPIResponse.php)

## 範例

[inline-code-attrs-start title = 'undoPageMigrations 範例'; type = 'php'; isFunctional = false; inline-code-attrs-end]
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
$undo_id = 'undo_id_example'; // string


try {
    $result = $apiInstance->undoPageMigrations($tenant_id, $undo_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->undoPageMigrations: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]