テナントのバッチジョブ(インポート、エクスポート、ページ移行など)を新しい順に返します。

## パラメータ

| 名前 | 型 | 場所 | 必須 | 説明 |
|------|------|----------|----------|-------------|
| tenantId | string | query | はい |  |
| type | string | query | いいえ | このタイプのジョブのみ。例: migrate-pages。 |
| status | string | query | いいえ | このステータスのジョブのみ: requested、running、success、failed。 |
| skip | integer | query | いいえ | ページングのためにスキップするジョブ数。 |

## レスポンス

戻り値: `GetBatchJobsAPIResponse`

## 例

[inline-code-attrs-start title = 'getBatchJobs の例'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final type = type_example; // String | このタイプのジョブのみ。例: migrate-pages。
final status = status_example; // String | このステータスのジョブのみ: requested、running、success、failed。
final skip = 56; // int | ページングのためにスキップするジョブ数。

try {
    final result = api_instance.getBatchJobs(tenantId, GetBatchJobsOptions(type: type, status: status, skip: skip));
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getBatchJobs: $e\n');
}
[inline-code-end]