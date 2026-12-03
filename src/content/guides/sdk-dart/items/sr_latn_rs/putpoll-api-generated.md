Priložite anketu uz komentar ili postavite celokupno stanje ankete koju već ima.

Opcije se uparuju po id: opcija poslata sa id-om postojeće opcije zadržava svoje glasove (i dobija novi naziv i poziciju), opcija poslata bez id-a se dodaje, a postojeće opcije koje nisu uključene u listu se uklanjaju zajedno sa glasovima datim na njima.

Ako se na anketi koja ima glasove ne zadrži nijedan id postojeće opcije, svi glasovi se brišu, pa tada treba replaceVotes=true.

## Parametri

| Naziv | Tip | Lokacija | Obavezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Da |  |
| commentId | string | path | Da |  |
| replaceVotes | boolean | query | Ne |  |

## Odgovor

Vraća: `SavePollResponse`

## Primer

[inline-code-attrs-start title = 'putPoll Primer'; type = ''; isFunctional = false; inline-code-attrs-end]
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