Oddajte glas na anketi, ali premaknite obstoječi glas na drugo možnost. Glasovalec ima največ en glas na
anketo, zato ponovni klic za istega glasovalca premakne njegov glas, namesto da bi ga dodal.

To upošteva nastavitve anket na spletnem mestu: če je glasovanje omogočeno samo prijavljenim uporabnikom, je
glas z le anonUserId zavrnjen, anonimni glasovi pa so omejeni po hitrosti na IP na anketo.

## Parametri

| Ime | Vrsta | Lokacija | Obvezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Da |  |

## Odgovor

Vrne: `CreatePollVoteResponse`

## Primer

[inline-code-attrs-start title = 'Primer createPollVote'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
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