Создаёт новую пробную учётную запись для ИИ-агента без участия человека. Для вызова не требуется API-ключ.

Ответ содержит идентификатор tenant, API-ключ, который сразу работает с REST API и MCP-сервером, а также URL для подтверждения (claim URL). Передайте этот URL человеку, для которого вы работаете: открыв его, войдя в FastComments, он привяжет учётную запись к себе. Неподтверждённые учётные записи и их ключи удаляются через 72 часа после создания. До подтверждения на учётную запись действуют стандартные ограничения пробного периода.

## Ответ

Возвращает: `CreateAgentTenantResponse`

## Пример

[inline-code-attrs-start title = 'Пример createAgentTenant'; type = ''; isFunctional = false; inline-code-attrs-end]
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