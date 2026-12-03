페이지의 사용자 지정 리액트 카운트를 조회하며, 선택적으로 리액트한 사용자 정보를 포함할 수 있습니다.

## 매개변수

| 이름 | 타입 | 위치 | 필수 | 설명 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 예 |  |
| urlId | string | query | 예 |  |
| includeUserInfo | string | query | 아니요 | "public"은 비공개 프로필 사용자를 제외하고, "include-private"은 포함합니다. |

## 응답

반환값: `GetPageReactsAPIResponse`

## 예제

[inline-code-attrs-start title = 'getPageReacts 예제'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// 필요한 경우 아래 주석을 해제하여 API 키에 접두사(예: Bearer)를 설정하세요
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final urlId = urlId_example; // String | 
final includeUserInfo = ; // PageReactIncludeUserInfo | \"public\"은 비공개 프로필 사용자를 제외하고, \"include-private\"은 포함합니다.

try {
    final result = api_instance.getPageReacts(tenantId, urlId, includeUserInfo);
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getPageReacts: $e\n');
}
[inline-code-end]