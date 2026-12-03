自訂頁面的反應計數，可選擇包含做出反應的使用者。

## 參數

| 名稱 | 類型 | 位置 | 必填 | 說明 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 是 |  |
| urlId | string | query | 是 |  |
| includeUserInfo | string | query | 否 | "public" 省略私人檔案的使用者，"include-private" 則包含他們。 |

## 回應

回傳：`GetPageReactsAPIResponse`

## 範例

[inline-code-attrs-start title = 'getPageReacts 範例'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final urlId = urlId_example; // String | 
final includeUserInfo = ; // PageReactIncludeUserInfo | \"public\" 省略私人檔案的使用者，\"include-private\" 則包含他們。

try {
    final result = api_instance.getPageReacts(tenantId, urlId, includeUserInfo);
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getPageReacts: $e\n');
}
[inline-code-end]