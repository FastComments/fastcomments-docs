Pojedinačni glasovi iza zbroja jedne ankete, od najstarijih prema najnovijima.

Anketa pripada komentaru, pa se glasovi uvijek dohvaćaju za jednu anketu istovremeno - commentId je obavezan. To
održava svaki upit na indeksima koje kolekcija već ima.

Poštuje privatnost ankete: glasovi anonimne ankete ne mogu se čitati (poll-anonymous), ni ovdje ni po id-u.

## Parametri

| Naziv | Tip | Lokacija | Obavezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Da |  |
| commentId | string | query | Da |  |
| voterId | string | query | Ne |  |
| optionId | string | query | Ne |  |
| skip | integer | query | Ne |  |

## Odgovor

Vraća: `GetPollVotesResponse`

## Primjer

[inline-code-attrs-start title = 'getPollVotes primjer'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Konfiguriraj API ključ autorizaciju: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// odkomentiraj dolje za postavljanje prefiksa (npr. Bearer) za API ključ, ako je potrebno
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