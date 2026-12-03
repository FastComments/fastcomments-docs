## 매개변수

| 이름 | 타입 | 위치 | 필수 | 설명 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 예 | 감사 로그를 읽어올 테넌트입니다. |
| limit | integer | query | 아니오 | 반환할 로그 수입니다. 최대 10000, 기본값은 1000입니다. |
| skip | integer | query | 아니오 | 페이징을 위해 건너뛸 로그 수입니다. |
| order | string | query | 아니오 | 이벤트 시간 기준 정렬 방향입니다. 기본값은 DESC(최신순)입니다. |
| after | integer | query | 아니오 |  |
| before | integer | query | 아니오 |  |
| username | string | query | 아니오 | 이 사용자 이름으로 수행된 이벤트만 반환합니다. |
| ip | string | query | 아니오 | 이 IP 주소에서 발생한 이벤트만 반환합니다. |
| crudType | string | query | 아니오 | 이 유형의 이벤트만 반환합니다: c, r, u, d 또는 login. |
| resourceName | string | query | 아니오 | 이 리소스에 대한 이벤트만 반환합니다. 예: User 또는 Moderator. |
| targetId | string | query | 아니오 | 영향을 받은 객체가 이 id를 가진 이벤트만 반환합니다. |
| target | string | query | 아니오 | 영향을 받은 객체의 라벨(예: 사용자 이름 또는 이메일)에 대해 대소문자를 구분하지 않는 부분 문자열 일치입니다. |
| includeManagedTenants | boolean | query | 아니오 | 이 테넌트가 관리하는 테넌트의 이벤트도 반환합니다. |

## 응답

반환: `GetAuditLogsResponse`

## 예제

[inline-code-attrs-start title = 'getAuditLogs 예제'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 감사 로그를 읽어올 테넌트입니다.
final limit = 56; // int | 반환할 로그 수입니다. 최대 10000, 기본값은 1000입니다.
final skip = 56; // int | 페이징을 위해 건너뛸 로그 수입니다.
final order = ; // SORTDIR | 이벤트 시간 기준 정렬 방향입니다. 기본값은 DESC(최신순)입니다.
final after = 789; // int | 
final before = 789; // int | 
final username = username_example; // String | 이 사용자 이름으로 수행된 이벤트만 반환합니다.
final ip = ip_example; // String | 이 IP 주소에서 발생한 이벤트만 반환합니다.
final crudType = crudType_example; // String | 이 유형의 이벤트만 반환합니다: c, r, u, d 또는 login.
final resourceName = resourceName_example; // String | 이 리소스에 대한 이벤트만 반환합니다. 예: User 또는 Moderator.
final targetId = targetId_example; // String | 영향을 받은 객체가 이 id를 가진 이벤트만 반환합니다.
final target = target_example; // String | 영향을 받은 객체의 라벨(예: 사용자 이름 또는 이메일)에 대해 대소문자를 구분하지 않는 부분 문자열 일치입니다.
final includeManagedTenants = true; // bool | 이 테넌트가 관리하는 테넌트의 이벤트도 반환합니다.

try {
    final result = api_instance.getAuditLogs(tenantId, GetAuditLogsOptions(limit: limit, skip: skip, order: order, after: after, before: before, username: username, ip: ip, crudType: crudType, resourceName: resourceName, targetId: targetId, target: target, includeManagedTenants: includeManagedTenants));
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getAuditLogs: $e\n');
}
[inline-code-end]