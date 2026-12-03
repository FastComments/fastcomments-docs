De enkelte stemmer bag en afstemnings resultater, ældste først.

En afstemning hører til en kommentar, så stemmer læses altid én afstemning ad gangen - commentId er påkrævet. Det
holder alle forespørgsler på de indeks, som samlingen allerede har.

Overholder afstemningens privatliv: en anonym afstemnings stemmer kan ikke læses (poll-anonymous), hverken her eller via id.

## Parametre

| Navn | Type | Placering | Påkrævet | Beskrivelse |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja |  |
| commentId | string | query | Ja |  |
| voterId | string | query | Nej |  |
| optionId | string | query | Nej |  |
| skip | integer | query | Nej |  |

## Svar

Returnerer: `GetPollVotesResponse`

## Eksempel

[inline-code-attrs-start title = 'getPollVotes Eksempel'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Konfigurer API-nøglegodkendelse: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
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