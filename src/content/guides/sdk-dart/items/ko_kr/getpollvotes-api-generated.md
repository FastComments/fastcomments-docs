한 설문(poll)의 집계 결과를 이루는 개별 투표들로, 오래된 순서부터 표시됩니다.

설문은 댓글에 속하므로, 투표는 항상 한 번에 한 설문씩만 읽을 수 있습니다 - commentId가 필수입니다. 이를 통해 모든 쿼리가 컬렉션이 이미 가지고 있는 인덱스를 사용하게 됩니다.

설문의 개인정보 보호 설정을 따릅니다: 익명 설문의 투표는 여기서나 id로도 읽을 수 없습니다 (poll-anonymous).

## 매개변수

| 이름 | 타입 | 위치 | 필수 | 설명 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 예 |  |
| commentId | string | query | 예 |  |
| voterId | string | query | 아니요 |  |
| optionId | string | query | 아니요 |  |
| skip | integer | query | 아니요 |  |

## 응답

반환: `GetPollVotesResponse`

## 예제

[inline-code-attrs-start title = 'getPollVotes 예제'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final commentId = commentId_example; // String | 
final voterId = voterId_example; // String | 
final optionId = optionId_example; // String | 
final skip = 56; // int | 

try {
    final result = api_instance.getPollVotes(tenantId, commentId, GetPollVotesOptions(voterId: voterId, optionId: optionId, skip: skip));
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getPollVotes: $e\n');
}
[inline-code-end]