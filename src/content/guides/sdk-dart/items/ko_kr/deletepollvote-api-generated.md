투표를 취소합니다. 투표가 이루어진 선택지는 집계를 되돌려받습니다.

## 매개변수

| 이름 | 타입 | 위치 | 필수 | 설명 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 예 |  |
| id | string | path | 예 |  |

## 응답

반환: `DeletePollVoteResponse`

## 예제

[inline-code-attrs-start title = 'deletePollVote 예제'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// 필요한 경우 API 키에 접두사(예: Bearer)를 설정하려면 아래 주석을 해제하세요
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final id = id_example; // String | 

try {
    final result = api_instance.deletePollVote(tenantId, id);
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->deletePollVote: $e\n');
}
[inline-code-end]