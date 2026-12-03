Afgiv en stemme i en afstemning, eller flyt en eksisterende stemme til en anden mulighed. En vælger har højst én stemme pr.
afstemning, så et nyt kald for samme vælger flytter deres stemme frem for at tilføje en ny.

Dette følger sitets afstemningsindstillinger: hvis afstemning kun er for loggede brugere, afvises en stemme med kun en
anonUserId, og anonyme stemmer er ratebegrænsede pr. IP pr. afstemning.

## Parametre

| Navn | Type | Placering | Påkrævet | Beskrivelse |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja |  |

## Svar

Returnerer: `CreatePollVoteResponse`

## Eksempel

[inline-code-attrs-start title = 'createPollVote Eksempel'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Konfigurer API-nøgleautentificering: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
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