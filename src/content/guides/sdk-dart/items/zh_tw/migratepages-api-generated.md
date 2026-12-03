將批次工作加入佇列，把留言、頁面及相關記錄從一個 urlId 或網域遷移到另一個。
「urlId」遷移僅比對完全相同的 urlId。「domain」遷移則會在每個 urlId 與 url 中進行尋找/取代。
輪詢 GET /api/v1/batch-jobs/{batchJobId}：完成後會包含每次遷移的結果與 undoId。

## 參數

| 名稱 | 類型 | 位置 | 必填 | 說明 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 是 |  |

## 回應

回傳：`QueuePageMigrationJobAPIResponse`

## 範例

[inline-code-attrs-start title = 'migratePages 範例'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final migrateAPIPagesData = MigrateAPIPagesData(); // MigrateAPIPagesData | 

try {
    final result = api_instance.migratePages(tenantId, migrateAPIPagesData);
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->migratePages: $e\n');
}
[inline-code-end]