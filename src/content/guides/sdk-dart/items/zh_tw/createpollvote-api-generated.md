在投票中記錄一票，或將現有的票移至不同的選項。每位投票者在每個投票中最多只有一票，因此對同一位投票者再次呼叫此方法會移動其票，而不是新增一票。

此操作遵循網站的投票設定：若投票設定為僅限已登入使用者，則僅帶有 anonUserId 的投票會被拒絕，且匿名投票會依 IP 並按每個投票進行速率限制。

## 參數

| 名稱 | 類型 | 位置 | 必填 | 說明 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 是 |  |

## 回應

回傳：`CreatePollVoteResponse`

## 範例

[inline-code-attrs-start title = 'createPollVote 範例'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final createPollVoteBody = CreatePollVoteBody(); // CreatePollVoteBody | 

try {
    final result = api_instance.createPollVote(tenantId, createPollVoteBody);
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->createPollVote: $e\n');
}
[inline-code-end]