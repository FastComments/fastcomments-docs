Креира нови пробни налог за AI агента без људске регистрације. Није потребан API кључ за позив овог ендпоинта.

Одговор садржи ID станара (tenant id), API кључ који одмах ради са REST API-јем и MCP сервером, и URL за преузимање налога. Дајте URL за преузимање особи за којом радите: отварање тог URL-а док је пријављен на FastComments повезује налог са њим. Непреузети налози, заједно са својим кључевима, бришу се 72 сата након креирања. Док се не преузме, налог има стандардна пробна ограничења.

## Одговор

Враћа: `CreateAgentTenantResponse`

## Пример

[inline-code-attrs-start title = 'createAgentTenant пример'; type = ''; isFunctional = false; inline-code-attrs-end]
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