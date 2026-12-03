## 매개변수

| 이름 | 타입 | 위치 | 필수 | 설명 |
|------|------|----------|----------|-------------|
| tenantId | string | path | 예 |  |
| urlId | string | query | 예 |  |
| sso | string | query | 아니요 |  |
| includeUserInfo | string | query | 아니요 | 설정하면 각 react id에 대한 사용자 정보(아바타 및 사용자 이름)를 반환합니다. "public"만 허용되며, 이 경우 비공개 프로필은 제외됩니다. |

## 응답

반환값: `GetV2PageReacts`

## 예제

[inline-code-attrs-start title = 'getV2PageReacts 예제'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';

final api_instance = PublicApi();
final tenantId = tenantId_example; // String | 
final urlId = urlId_example; // String | 
final sso = sso_example; // String | 
final includeUserInfo = ; // PageReactIncludeUserInfo | 설정하면 각 react id에 대한 사용자 정보(아바타 및 사용자 이름)를 반환합니다. \"public\"만 허용되며, 이 경우 비공개 프로필은 제외됩니다.

try {
    final result = api_instance.getV2PageReacts(tenantId, urlId, GetV2PageReactsOptions(sso: sso, includeUserInfo: includeUserInfo));
    print(result);
} catch (e) {
    print('Exception when calling PublicApi->getV2PageReacts: $e\n');
}
[inline-code-end]