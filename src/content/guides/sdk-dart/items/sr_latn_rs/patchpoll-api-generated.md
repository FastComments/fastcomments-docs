Izmenite anketu na licu mesta, zadržavajući njene rezultate: promenite pitanje, preimenujte opciju, zatvorite je ili je ponovo otvorite,
ili promenite ko može da vidi glasače. Opcije se adresiraju pomoću id - da biste ih dodali, uklonili ili promenili redosled, pošaljite PUT sa celom listom.

## Parametri

| Naziv | Tip | Lokacija | Obavezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Da |  |
| commentId | string | path | Da |  |

## Odgovor

Vraća: `SavePollResponse`

## Primer

[inline-code-attrs-start title = 'patchPoll Primer'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Konfiguriši API ključ autorizaciju: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// otkomentariši ispod da podesiš prefiks (npr. Bearer) za API ključ, ako je potrebno
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final commentId = commentId_example; // String | 
final commentPollPatch = CommentPollPatch(); // CommentPollPatch | 

try {
    final result = api_instance.patchPoll(tenantId, commentId, commentPollPatch);
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->patchPoll: $e\n');
}
[inline-code-end]