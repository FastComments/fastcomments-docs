투표(poll)에 새 투표를 기록하거나, 기존 투표를 다른 선택지로 이동합니다. 투표자는 투표당 최대 하나의 표를 가질 수 있으므로, 동일한 투표자에 대해 이 API를 다시 호출하면 표가 추가되는 것이 아니라 기존 표가 이동됩니다.

이 API는 사이트의 투표 설정을 따릅니다: 투표가 로그인 사용자로만 제한된 경우 anonUserId만 있는 투표는 거부되며, 익명 투표는 IP 및 투표별로 속도 제한이 적용됩니다.

## 매개변수

| 이름 | 타입 | 위치 | 필수 | 설명 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 예 |  |

## 응답

반환값: `CreatePollVoteResponse`

## 예제

[inline-code-attrs-start title = 'createPollVote 예제'; type = ''; isFunctional = false; inline-code-attrs-end]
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