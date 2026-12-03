Povucite glas. Opcija na koju je glas dat vraća svoj zbir.

## Parametri

| Naziv | Tip | Lokacija | Obavezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Da |  |
| id | string | path | Da |  |

## Odgovor

Vraća: `DeletePollVoteResponse`

## Primer

[inline-code-attrs-start title = 'deletePollVote Primer'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Konfiguriši API ključ autorizaciju: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// otkomentiši ispod da podesiš prefiks (npr. Bearer) za API ključ, ako je potrebno
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final id = id_example; // String | 

try {
    final result = api_instance.deletePollVote(tenantId, id);
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->deletePollVote: $e\n');
}
[inline-code-end]