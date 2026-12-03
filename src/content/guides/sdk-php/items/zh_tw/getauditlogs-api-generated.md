## 參數

| 名稱 | 類型 | 位置 | 必填 | 說明 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 是 | 要讀取稽核日誌的租戶。 |
| limit | integer | query | 否 | 要返回的日誌數量。最大 10000，預設為 1000。 |
| skip | integer | query | 否 | 要跳過的日誌數量，用於分頁。 |
| order | string | query | 否 | 事件時間的排序方向。預設為 DESC（最新的在前）。 |
| after | integer | query | 否 |  |
| before | integer | query | 否 |  |
| username | string | query | 否 | 僅返回由此使用者名稱執行的事件。 |
| ip | string | query | 否 | 僅返回來自此 IP 位址的事件。 |
| crudType | string | query | 否 | 僅返回此類型的事件：c、r、u、d 或 login。 |
| resourceName | string | query | 否 | 僅返回此資源的事件，例如 User 或 Moderator。 |
| targetId | string | query | 否 | 僅返回受影響物件具有此 id 的事件。 |
| target | string | query | 否 | 對受影響物件的標籤進行不區分大小寫的子字串匹配，例如使用者名稱或電子郵件。 |
| includeManagedTenants | boolean | query | 否 | 同時返回此租戶所管理的租戶的事件。 |

## 回應

返回：[`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/GetAuditLogsResponse.php)

## 範例

[inline-code-attrs-start title = 'getAuditLogs 範例'; type = 'php'; isFunctional = false; inline-code-attrs-end]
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

$tenant_id = 'tenant_id_example'; // string | 要讀取稽核日誌的租戶。
$options = [
    'limit' => 56, // int | 要返回的日誌數量。最大 10000，預設為 1000。
    'skip' => 56, // int | 要跳過的日誌數量，用於分頁。
    'order' => new \FastComments\Client\Model\\FastComments\Client\Model\SORTDIR(), // \FastComments\Client\Model\SORTDIR | 事件時間的排序方向。預設為 DESC（最新的在前）。
    'after' => 56, // int
    'before' => 56, // int
    'username' => 'username_example', // string | 僅返回由此使用者名稱執行的事件。
    'ip' => 'ip_example', // string | 僅返回來自此 IP 位址的事件。
    'crud_type' => 'crud_type_example', // string | 僅返回此類型的事件：c、r、u、d 或 login。
    'resource_name' => 'resource_name_example', // string | 僅返回此資源的事件，例如 User 或 Moderator。
    'target_id' => 'target_id_example', // string | 僅返回受影響物件具有此 id 的事件。
    'target' => 'target_example', // string | 對受影響物件的標籤進行不區分大小寫的子字串匹配，例如使用者名稱或電子郵件。
    'include_managed_tenants' => True, // bool | 同時返回此租戶所管理的租戶的事件。
];


try {
    $result = $apiInstance->getAuditLogs($tenant_id, $options);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->getAuditLogs: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]