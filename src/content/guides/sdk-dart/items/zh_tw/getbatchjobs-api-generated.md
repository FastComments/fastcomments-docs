租戶的批次工作(匯入、匯出、頁面遷移等),最新的排在最前面。

## 參數

| 名稱 | 類型 | 位置 | 必填 | 說明 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 是 |  |
| type | string | query | 否 | 僅限此類型的工作,例如 migrate-pages。 |
| status | string | query | 否 | 僅限此狀態的工作:requested、running、success 或 failed。 |
| skip | integer | query | 否 | 要跳過的工作數量,用於分頁。 |

## 回應

回傳:`GetBatchJobsAPIResponse`

## 範例

[inline-code-attrs-start title = 'getBatchJobs 範例'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final type = type_example; // String | 僅限此類型的工作,例如 migrate-pages。
final status = status_example; // String | 僅限此狀態的工作:requested、running、success 或 failed。
final skip = 56; // int | 要跳過的工作數量,用於分頁。

try {
    final result = api_instance.getBatchJobs(tenantId, GetBatchJobsOptions(type: type, status: status, skip: skip));
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getBatchJobs: $e\n');
}
[inline-code-end]