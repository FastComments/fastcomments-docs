ページのカスタムリアクション数を取得します。オプションでリアクションしたユーザーも含められます。

## パラメータ

| 名前 | 型 | 場所 | 必須 | 説明 |
|------|------|----------|----------|-------------|
| tenantId | string | query | はい |  |
| urlId | string | query | はい |  |
| includeUserInfo | string | query | いいえ | "public" は非公開プロフィールのユーザーを除外し、"include-private" はそれらを含めます。 |

## レスポンス

戻り値: `GetPageReactsAPIResponse`

## 例

[inline-code-attrs-start title = 'getPageReacts の例'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final urlId = urlId_example; // String | 
final includeUserInfo = ; // PageReactIncludeUserInfo | \"public\" は非公開プロフィールのユーザーを除外し、\"include-private\" はそれらを含めます。

try {
    final result = api_instance.getPageReacts(tenantId, urlId, includeUserInfo);
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getPageReacts: $e\n');
}
[inline-code-end]