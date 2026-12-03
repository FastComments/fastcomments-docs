Създава нов пробен акаунт за AI агент без човешка регистрация. Не е необходим API ключ за извикването.

Отговорът съдържа tenant id, API ключ, който работи веднага срещу REST API-то и MCP сървъра, и claim URL. Предайте claim URL-а на човека, за когото работите: отварянето му, докато сте влезли във FastComments, свързва акаунта с него. Непретендирани акаунти и техните ключове се изтриват 72 часа след създаването. До претендиране акаунтът има стандартните пробни ограничения.

## Отговор

Връща: `CreateAgentTenantResponse`

## Пример

[inline-code-attrs-start title = 'Пример за createAgentTenant'; type = ''; isFunctional = false; inline-code-attrs-end]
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