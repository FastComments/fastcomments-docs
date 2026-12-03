Прикріпіть опитування до коментаря або встановіть повний стан опитування, яке вже існує.

Параметри збігаються за id: параметр, надісланий з id існуючого параметра, зберігає свої голоси (і отримує нову мітку та позицію), параметр без id додається, а наявні параметри, відсутні у списку, видаляються разом із поданими за них голосами.

Якщо не залишити жодного існуючого id параметра в опитуванні, що має голоси, усі вони будуть видалені, тому для цього потрібен replaceVotes=true.

## Параметри

| Назва | Тип | Розташування | Обов'язково | Опис |
|------|------|----------|----------|-------------|
| tenantId | string | query | Так |  |
| commentId | string | path | Так |  |
| replaceVotes | boolean | query | Ні |  |

## Відповідь

Повертає: `SavePollResponse`

## Приклад

[inline-code-attrs-start title = 'Приклад putPoll'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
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