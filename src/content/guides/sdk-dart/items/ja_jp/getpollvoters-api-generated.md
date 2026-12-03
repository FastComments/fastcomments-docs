どの選択肢に誰が投票したか。匿名投票では回答は返されず、管理者限定の投票では管理者またはモデレーターに対してのみ回答が返されます。

## パラメーター

| 名前 | 型 | 場所 | 必須 | 説明 |
|------|------|----------|----------|-------------|
| tenantId | string | path | はい |  |
| commentId | string | path | はい |  |
| urlId | string | query | いいえ |  |
| page | integer | query | いいえ |  |
| search | string | query | いいえ |  |
| sso | string | query | いいえ |  |

## レスポンス

戻り値: `GetPollVoterNamesSuccessResponse`

## 例

[inline-code-attrs-start title = 'getPollVoters の例'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';

final api_instance = PublicApi();
final tenantId = tenantId_example; // String | 
final commentId = commentId_example; // String | 
final urlId = urlId_example; // String | 
final page = 56; // int | 
final search = search_example; // String | 
final sso = sso_example; // String | 

try {
    final result = api_instance.getPollVoters(tenantId, commentId, GetPollVotersOptions(urlId: urlId, page: page, search: search, sso: sso));
    print(result);
} catch (e) {
    print('Exception when calling PublicApi->getPollVoters: $e\n');
}
[inline-code-end]