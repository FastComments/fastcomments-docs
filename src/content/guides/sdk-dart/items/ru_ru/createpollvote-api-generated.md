Проголосуйте в опросе или переместите существующий голос на другой вариант. У избирателя не более одного голоса на
опрос, поэтому повторный вызов для того же избирателя перемещает его голос, а не добавляет новый.

Действуют настройки опросов сайта: если голосование разрешено только вошедшим пользователям, голос с одним лишь
anonUserId будет отклонён, а анонимные голоса ограничены по частоте на IP на каждый опрос.

## Параметры

| Имя | Тип | Расположение | Обязательный | Описание |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да |  |

## Ответ

Возвращает: `CreatePollVoteResponse`

## Пример

[inline-code-attrs-start title = 'Пример createPollVote'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Настройте авторизацию по API-ключу: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// раскомментируйте ниже, чтобы задать префикс (например, Bearer) для API-ключа, если требуется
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