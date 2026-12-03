Priložite anketu komentar ili postavite potpuno stanje ankete koju već ima.

Opcije se podudaraju po id: opcija poslana s id postojeće opcije zadržava svoje glasove (i preuzima novi
naziv i poziciju), opcija poslana bez id dodaje se, a postojeće opcije izostavljene s popisa
uklanjaju se zajedno s glasovima danima na njima.

Ako se na anketi koja ima glasove ne zadrži nijedan postojeći id opcije, svi se brišu, pa je za to potrebno replaceVotes=true.

## Parametri

| Naziv | Tip | Lokacija | Obavezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Da |  |
| commentId | string | path | Da |  |
| replaceVotes | boolean | query | Ne |  |

## Odgovor

Vraća: `SavePollResponse`

## Primjer

[inline-code-attrs-start title = 'putPoll Primjer'; type = ''; isFunctional = false; inline-code-attrs-end]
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