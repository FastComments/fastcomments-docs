ある urlId またはドメインから別の urlId またはドメインへ、コメント、ページ、および関連レコードを移動するバッチジョブをキューに入れます。
"urlId" の移行は完全に一致する urlId のみを対象とします。"domain" の移行は、すべての urlId と url 内の値を検索して置換します。
GET /api/v1/batch-jobs/{batchJobId} をポーリングしてください。完了すると、移行ごとの結果と undoId が含まれます。

## パラメータ

| 名前 | 型 | 場所 | 必須 | 説明 |
|------|------|----------|----------|-------------|
| tenantId | string | query | はい |  |

## レスポンス

戻り値: `QueuePageMigrationJobAPIResponse`

## 例

[inline-code-attrs-start title = 'migratePages の例'; type = ''; isFunctional = false; inline-code-attrs-end]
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