將批次工作排入佇列，以最新到最舊的順序還原某個 migrate-pages 工作的所有遷移。可用期限為 90 天。
遷移之後有變更的記錄將保持不變，因此之後的編輯永遠不會被覆寫。
請輪詢 GET /api/v1/batch-jobs/{batchJobId} 以取得已還原/已略過的數量。

## 參數

| 名稱 | 類型 | 位置 | 必填 | 說明 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 是 |  |
| undoId | string | path | 是 |  |

## 回應

回傳：`QueuePageMigrationJobAPIResponse`

## 範例

[inline-code-attrs-start title = 'undoPageMigrations 範例'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final undoId = undoId_example; // String | 

try {
    final result = api_instance.undoPageMigrations(tenantId, undoId);
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->undoPageMigrations: $e\n');
}
[inline-code-end]