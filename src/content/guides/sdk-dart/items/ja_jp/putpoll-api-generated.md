コメントに投票(ポール)を添付するか、既に添付されている投票の完全な状態を設定します。

オプションは id によって照合されます。既存のオプションの id と共に送信されたオプションは投票を保持し(新しいラベルと位置を適用します)、id なしで送信されたオプションは追加され、リストに含まれていない既存のオプションは、それに対して投じられた投票と共に削除されます。

投票が存在する投票から既存のオプションの id をすべて除外すると、それらはすべて削除されるため、その場合は replaceVotes=true が必要です。

## パラメーター

| Name | Type | Location | Required | Description |
|------|------|----------|----------|-------------|
| tenantId | string | query | Yes |  |
| commentId | string | path | Yes |  |
| replaceVotes | boolean | query | No |  |

## レスポンス

戻り値: `SavePollResponse`

## 例

[inline-code-attrs-start title = 'putPoll の例'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final commentId = commentId_example; // String | 
final commentPollPutInput = CommentPollPutInput(); // CommentPollPutInput | 
final replaceVotes = true; // bool | 

try {
    final result = api_instance.putPoll(tenantId, commentId, commentPollPutInput, replaceVotes);
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->putPoll: $e\n');
}
[inline-code-end]