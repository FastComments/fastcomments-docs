Allega un sondaggio a un commento, o imposta lo stato completo del sondaggio che ha già.

Le opzioni vengono abbinate per id: un'opzione inviata con l'id di un'opzione esistente mantiene i suoi voti (e assume la
nuova etichetta e posizione), un'opzione inviata senza id viene aggiunta, e le opzioni esistenti omesse dalla lista
vengono rimosse insieme ai voti espressi su di esse.

Non mantenere alcun id di opzione esistente su un sondaggio che ha voti li cancella tutti, quindi è necessario replaceVotes=true.

## Parametri

| Nome | Tipo | Posizione | Obbligatorio | Descrizione |
|------|------|----------|----------|-------------|
| tenantId | string | query | Sì |  |
| commentId | string | path | Sì |  |
| replaceVotes | boolean | query | No |  |

## Risposta

Restituisce: `SavePollResponse`

## Esempio

[inline-code-attrs-start title = 'Esempio di putPoll'; type = ''; isFunctional = false; inline-code-attrs-end]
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