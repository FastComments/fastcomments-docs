Редагуйте опитування на місці, зберігаючи його підрахунки: змініть запитання, перейменуйте варіант, закрийте або знову відкрийте його,
або змініть, хто може бачити виборців. Варіанти адресуються за id — щоб додати, видалити або змінити їх порядок, надішліть PUT з повним списком.

## Параметри

| Назва | Тип | Розташування | Обовʼязковий | Опис |
|------|------|----------|----------|-------------|
| tenantId | string | query | Так |  |
| commentId | string | path | Так |  |

## Відповідь

Повертає: `SavePollResponse`

## Приклад

[inline-code-attrs-start title = 'Приклад patchPoll'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Налаштуйте авторизацію за API-ключем: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// розкоментуйте нижче, щоб налаштувати префікс (наприклад Bearer) для API-ключа, за потреби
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