Прикачите анкету на коментар или поставите целокупно стање анкете коју већ има.

Опције се подударају по id: опција послата са id постојеће опције задржава своје гласове (и преузима нову ознаку и позицију), опција послата без id се додаје, а постојеће опције које нису укључене у листу се уклањају заједно са гласовима даним на њих.

Ако се на анкети која има гласове не задржи ниједан постојећи id опције, сви гласови се бришу, тако да је за то потребно replaceVotes=true.

## Параметри

| Назив | Тип | Локација | Обавезно | Опис |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да |  |
| commentId | string | path | Да |  |
| replaceVotes | boolean | query | Не |  |

## Одговор

Враћа: `SavePollResponse`

## Пример

[inline-code-attrs-start title = 'putPoll Пример'; type = ''; isFunctional = false; inline-code-attrs-end]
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