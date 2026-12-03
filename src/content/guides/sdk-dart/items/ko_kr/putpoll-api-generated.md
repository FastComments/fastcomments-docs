댓글에 투표를 추가하거나, 이미 존재하는 투표의 전체 상태를 설정합니다.

옵션은 id로 매칭됩니다: 기존 옵션의 id와 함께 전송된 옵션은 투표 수를 유지하며(새 레이블과 위치를 적용합니다), id 없이 전송된 옵션은 추가되고, 목록에서 누락된 기존 옵션은 해당 옵션에 대한 투표와 함께 제거됩니다.

투표가 있는 투표에서 기존 옵션 id를 하나도 유지하지 않으면 모든 투표가 삭제되므로, 이 경우 replaceVotes=true가 필요합니다.

## 매개변수

| 이름 | 타입 | 위치 | 필수 | 설명 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 예 |  |
| commentId | string | path | 예 |  |
| replaceVotes | boolean | query | 아니요 |  |

## 응답

반환: `SavePollResponse`

## 예제

[inline-code-attrs-start title = 'putPoll 예제'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO API 키 인증 구성: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// 필요한 경우 API 키에 접두사(예: Bearer)를 설정하려면 아래 주석을 해제하세요
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final commentId = commentId_example; // String | 
final commentPollPutInput = CommentPollPutInput(); // CommentPollPutInput | 
final replaceVotes = true; // bool | 

try {
    final result = api_instance.putPoll(tenantId, commentId, commentPollPutInput, replaceVotes);
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->putPoll: $e\n');
}
[inline-code-end]