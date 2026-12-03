인간의 가입 절차 없이 AI 에이전트를 위한 새로운 체험 계정을 생성합니다. 이 호출에는 API 키가 필요하지 않습니다.

응답에는 테넌트 ID, REST API 및 MCP 서버에 즉시 사용할 수 있는 API 키, 그리고 클레임 URL이 포함됩니다. 클레임 URL을 작업 대상인 인간에게 전달하세요: FastComments에 로그인한 상태에서 해당 URL을 열면 계정이 그 사람에게 연결됩니다. 클레임되지 않은 계정과 해당 키는 생성 후 72시간 후에 삭제됩니다. 클레임되기 전까지 계정은 표준 체험 한도가 적용됩니다.

## 응답

반환: `CreateAgentTenantResponse`

## 예제

[inline-code-attrs-start title = 'createAgentTenant 예제'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';

final api_instance = DefaultApi();
final createAgentTenantBody = CreateAgentTenantBody(); // CreateAgentTenantBody | 

try {
    final result = api_instance.createAgentTenant(createAgentTenantBody);
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->createAgentTenant: $e\n');
}
[inline-code-end]