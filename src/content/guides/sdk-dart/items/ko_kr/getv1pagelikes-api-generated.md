## 매개변수

| 이름 | 타입 | 위치 | 필수 | 설명 |
|------|------|----------|----------|-------------|
| tenantId | string | path | 예 |  |
| urlId | string | query | 예 |  |
| sso | string | query | 아니요 |  |
| includeUserInfo | string | query | 아니요 | 설정하면 페이지를 좋아요한 사용자(아바타 및 사용자 이름)를 반환합니다. "public"만 허용되며, 이는 비공개 프로필을 제외합니다. |

## 응답

반환: `GetV1PageLikes`

## 예제

[inline-code-attrs-start title = 'getV1PageLikes 예제'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';

final api_instance = PublicApi();
final tenantId = tenantId_example; // String | 
final urlId = urlId_example; // String | 
final sso = sso_example; // String | 
final includeUserInfo = ; // PageReactIncludeUserInfo | 설정하면 페이지를 좋아요한 사용자(아바타 및 사용자 이름)를 반환합니다. \"public\"만 허용되며, 이는 비공개 프로필을 제외합니다.

try {
    final result = api_instance.getV1PageLikes(tenantId, urlId, GetV1PageLikesOptions(sso: sso, includeUserInfo: includeUserInfo));
    print(result);
} catch (e) {
    print('Exception when calling PublicApi->getV1PageLikes: $e\n');
}
[inline-code-end]