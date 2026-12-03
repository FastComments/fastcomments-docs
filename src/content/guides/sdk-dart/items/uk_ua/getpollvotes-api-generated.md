Окремі голоси за підсумками одного опитування, від найстаріших до новіших.

Опитування належить до коментаря, тому голоси завжди читаються по одному опитуванню за раз — commentId є обов'язковим. Це
зберігає кожен запит на індексах, які колекція вже має.

Дотримується конфіденційності опитування: голоси анонімного опитування не можна читати (poll-anonymous), ні тут, ні за id.

## Параметри

| Назва | Тип | Розташування | Обов'язковий | Опис |
|------|------|----------|----------|-------------|
| tenantId | string | query | Так |  |
| commentId | string | query | Так |  |
| voterId | string | query | Ні |  |
| optionId | string | query | Ні |  |
| skip | integer | query | Ні |  |

## Відповідь

Повертає: `GetPollVotesResponse`

## Приклад

[inline-code-attrs-start title = 'Приклад getPollVotes'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Налаштувати авторизацію за API-ключем: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// розкоментуйте нижче, щоб налаштувати префікс (наприклад Bearer) для API-ключа, за потреби
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final commentId = commentId_example; // String | 
final voterId = voterId_example; // String | 
final optionId = optionId_example; // String | 
final skip = 56; // int | 

try {
    final result = api_instance.getPollVotes(tenantId, commentId, GetPollVotesOptions(voterId: voterId, optionId: optionId, skip: skip));
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getPollVotes: $e\n');
}
[inline-code-end]