## パラメータ

| 名前 | 型 | 場所 | 必須 | 説明 |
|------|------|----------|----------|-------------|
| tenantId | string | path | はい |  |
| urlId | string | query | はい |  |
| sso | string | query | いいえ |  |
| includeUserInfo | string | query | いいえ | 設定すると、ページに「いいね」したユーザー（アバターとユーザー名）を返します。「public」のみ指定可能で、非公開プロフィールは除外されます。 |

## レスポンス

戻り値: `GetV1PageLikes`

## 例

[inline-code-attrs-start title = 'getV1PageLikes の例'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';

final api_instance = PublicApi();
final tenantId = tenantId_example; // String | 
final urlId = urlId_example; // String | 
final sso = sso_example; // String | 
final includeUserInfo = ; // PageReactIncludeUserInfo | 設定すると、ページに「いいね」したユーザー（アバターとユーザー名）を返します。「public」のみ指定可能で、非公開プロフィールは除外されます。

try {
    final result = api_instance.getV1PageLikes(tenantId, urlId, GetV1PageLikesOptions(sso: sso, includeUserInfo: includeUserInfo));
    print(result);
} catch (e) {
    print('Exception when calling PublicApi->getV1PageLikes: $e\n');
}
[inline-code-end]