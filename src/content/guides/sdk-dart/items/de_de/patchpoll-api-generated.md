Bearbeiten Sie eine Umfrage direkt, ohne die Stimmen zu verlieren: Ändern Sie die Frage, benennen Sie eine Option um, schließen oder öffnen Sie sie erneut,
oder ändern Sie, wer die Wähler sehen darf. Optionen werden über die id adressiert - um sie hinzuzufügen, zu entfernen oder neu anzuordnen, übergeben Sie die vollständige Liste per PUT.

## Parameter

| Name | Typ | Ort | Erforderlich | Beschreibung |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja |  |
| commentId | string | path | Ja |  |

## Antwort

Gibt zurück: `SavePollResponse`

## Beispiel

[inline-code-attrs-start title = 'patchPoll Beispiel'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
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