집계 값을 유지한 채로 설문조사를 그 자리에서 편집합니다: 질문 변경, 옵션 레이블 변경, 설문조사 닫기 또는 다시 열기,
투표자를 볼 수 있는 대상 변경 등이 가능합니다. 옵션은 id로 지정됩니다 - 옵션을 추가, 제거 또는 재정렬하려면 전체 목록을 PUT하세요.

## 매개변수

| 이름 | 타입 | 위치 | 필수 | 설명 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 예 |  |
| commentId | string | path | 예 |  |

## 응답

반환: `SavePollResponse`

## 예제

[inline-code-attrs-start title = 'patchPoll 예제'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final commentId = commentId_example; // String | 
final commentPollPatch = CommentPollPatch(); // CommentPollPatch | 

try {
    final result = api_instance.patchPoll(tenantId, commentId, commentPollPatch);
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->patchPoll: $e\n');
}
[inline-code-end]