Les votes individuels derrière les totaux d'un sondage, du plus ancien au plus récent.

Un sondage appartient à un commentaire, donc les votes sont toujours lus un sondage à la fois - commentId est requis. Cela
garantit que chaque requête utilise les index que la collection possède déjà.

Respecte la confidentialité du sondage : les votes d'un sondage anonyme ne peuvent pas être lus (poll-anonymous), ni ici ni par id.

## Paramètres

| Nom | Type | Emplacement | Requis | Description |
|------|------|----------|----------|-------------|
| tenantId | string | query | Oui |  |
| commentId | string | query | Oui |  |
| voterId | string | query | Non |  |
| optionId | string | query | Non |  |
| skip | integer | query | Non |  |

## Réponse

Retourne : `GetPollVotesResponse`

## Exemple

[inline-code-attrs-start title = 'Exemple getPollVotes'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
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