## 參數

| 名稱 | 類型 | 位置 | 必填 | 說明 |
|------|------|----------|----------|-------------|
| tenantId | string | path | 是 |  |
| urlId | string | query | 是 |  |
| sso | string | query | 否 |  |
| includeUserInfo | string | query | 否 | 設定後，將回傳按讚此頁面的使用者（頭像與使用者名稱）。僅接受 "public"，此選項會省略私人個人資料。 |

## 回應

回傳：`GetV1PageLikes`

## 範例

[inline-code-attrs-start title = 'getV1PageLikes 範例'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';

final api_instance = PublicApi();
final tenantId = tenantId_example; // String | 
final urlId = urlId_example; // String | 
final sso = sso_example; // String | 
final includeUserInfo = ; // PageReactIncludeUserInfo | 設定後，將回傳按讚此頁面的使用者（頭像與使用者名稱）。僅接受 \"public\"，此選項會省略私人個人資料。

try {
    final result = api_instance.getV1PageLikes(tenantId, urlId, GetV1PageLikesOptions(sso: sso, includeUserInfo: includeUserInfo));
    print(result);
} catch (e) {
    print('Exception when calling PublicApi->getV1PageLikes: $e\n');
}
[inline-code-end]