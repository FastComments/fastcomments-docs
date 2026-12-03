Створює новий пробний обліковий запис для AI-агента без реєстрації людиною. Для виклику не потрібен API-ключ.

Відповідь містить ідентифікатор орендаря (tenant id), API-ключ, який одразу працює з REST API та
MCP-сервером, і URL для підтвердження. Передайте URL підтвердження людині, на яку ви працюєте: відкриття
посилання під час входу в FastComments прив'язує обліковий запис до неї. Непідтверджені облікові записи та
їхні ключі видаляються через 72 години після створення. До підтвердження обліковий запис має стандартні
обмеження пробного періоду.

## Відповідь

Повертає: `CreateAgentTenantResponse`

## Приклад

[inline-code-attrs-start title = 'Приклад createAgentTenant'; type = ''; isFunctional = false; inline-code-attrs-end]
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