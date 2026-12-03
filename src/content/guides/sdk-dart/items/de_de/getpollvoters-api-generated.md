Wer für welche Option abgestimmt hat. Anonyme Umfragen geben nie eine Antwort zurück, bei Umfragen nur für Admins wird nur für einen Admin oder Moderator geantwortet.

## Parameter

| Name | Typ | Ort | Erforderlich | Beschreibung |
|------|------|----------|----------|-------------|
| tenantId | string | path | Ja |  |
| commentId | string | path | Ja |  |
| urlId | string | query | Nein |  |
| page | integer | query | Nein |  |
| search | string | query | Nein |  |
| sso | string | query | Nein |  |

## Antwort

Gibt zurück: `GetPollVoterNamesSuccessResponse`

## Beispiel

[inline-code-attrs-start title = 'getPollVoters Beispiel'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';

final api_instance = PublicApi();
final tenantId = tenantId_example; // String | 
final commentId = commentId_example; // String | 
final urlId = urlId_example; // String | 
final page = 56; // int | 
final search = search_example; // String | 
final sso = sso_example; // String | 

try {
    final result = api_instance.getPollVoters(tenantId, commentId, GetPollVotersOptions(urlId: urlId, page: page, search: search, sso: sso));
    print(result);
} catch (e) {
    print('Exception when calling PublicApi->getPollVoters: $e\n');
}
[inline-code-end]