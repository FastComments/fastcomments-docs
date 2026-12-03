Записати голос у опитуванні або перемістити наявний голос до іншого варіанта. Виборець має щонайбільше один голос на опитування, тому повторний виклик для того самого виборця переміщує його голос, а не додає новий.

Це дотримується налаштувань опитувань сайту: якщо голосування дозволене лише для авторизованих користувачів, голос із лише anonUserId буде відхилено, а анонімні голоси обмежуються за частотою за IP на кожне опитування.

## Параметри

| Назва | Тип | Розташування | Обов'язково | Опис |
|------|------|----------|----------|-------------|
| tenantId | string | query | Так |  |

## Відповідь

Повертає: `CreatePollVoteResponse`

## Приклад

[inline-code-attrs-start title = 'Приклад createPollVote'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Налаштуйте авторизацію за API-ключем: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// розкоментуйте нижче, щоб налаштувати префікс (наприклад, Bearer) для API-ключа, за потреби
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final createPollVoteBody = CreatePollVoteBody(); // CreatePollVoteBody | 

try {
    final result = api_instance.createPollVote(tenantId, createPollVoteBody);
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->createPollVote: $e\n');
}
[inline-code-end]