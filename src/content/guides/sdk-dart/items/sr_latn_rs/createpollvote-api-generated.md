Zabeležite glas na anketi, ili premestite postojeći glas na drugu opciju. Glasnik ima najviše jedan glas po
anketi, tako da ponovni poziv za istog glasnika premešta njegov glas umesto da dodaje novi.

Ovo poštuje podešavanja ankete sajta: ako je glasanje dozvoljeno samo prijavljenim korisnicima, glas sa samo
anonUserId je odbijen, a anonimni glasovi su ograničeni po IP adresi po anketi.

## Parametri

| Naziv | Tip | Lokacija | Obavezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Da |  |

## Odgovor

Vraća: `CreatePollVoteResponse`

## Primer

[inline-code-attrs-start title = 'createPollVote Primer'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Konfiguriši API ključ autorizaciju: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// otkomentiši ispod za podešavanje prefiksa (npr. Bearer) za API ključ, ako je potrebno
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