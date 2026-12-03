## パラメータ

| 名前 | 型 | 場所 | 必須 | 説明 |
|------|------|----------|----------|-------------|
| tenantId | string | path | はい |  |
| urlId | string | query | はい |  |
| sso | string | query | いいえ |  |
| includeUserInfo | string | query | いいえ | 設定すると、各リアクションID(アバターとユーザー名)に対応するユーザーを返します。「public」のみが許可され、非公開プロフィールは除外されます。 |

## レスポンス

戻り値: `GetV2PageReacts`

## 例

[inline-code-attrs-start title = 'getV2PageReacts の例'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';

final api_instance = PublicApi();
final tenantId = tenantId_example; // String | 
final urlId = urlId_example; // String | 
final sso = sso_example; // String | 
final includeUserInfo = ; // PageReactIncludeUserInfo | 設定すると、各リアクションID(アバターとユーザー名)に対応するユーザーを返します。「public」のみが許可され、非公開プロフィールは除外されます。

try {
    final result = api_instance.getV2PageReacts(tenantId, urlId, GetV2PageReactsOptions(sso: sso, includeUserInfo: includeUserInfo));
    print(result);
} catch (e) {
    print('Exception when calling PublicApi->getV2PageReacts: $e\n');
}
[inline-code-end]