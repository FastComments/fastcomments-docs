Vedhæft en afstemning til en kommentar, eller angiv den fulde tilstand for den afstemning, den allerede har.

Svarmuligheder matches efter id: en mulighed, der sendes med id'et for en eksisterende mulighed, bevarer sine stemmer (og får den nye label og position), en mulighed, der sendes uden id, tilføjes, og eksisterende muligheder, der er udeladt af listen, fjernes sammen med de afgivne stemmer på dem.

Hvis man ikke beholder nogen eksisterende muligheds-id'er på en afstemning, der har stemmer, slettes alle stemmerne, så det kræver replaceVotes=true.

## Parametre

| Navn | Type | Placering | Påkrævet | Beskrivelse |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja |  |
| commentId | string | path | Ja |  |
| replaceVotes | boolean | query | Nej |  |

## Svar

Returnerer: `SavePollResponse`

## Eksempel

[inline-code-attrs-start title = 'putPoll Eksempel'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Konfigurer API-nøgleautorisation: api_key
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