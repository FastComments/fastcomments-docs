## Parametri

| Nome | Tipo | Posizione | Obbligatorio | Descrizione |
|------|------|----------|----------|-------------|
| tenantId | string | path | Sì |  |
| urlId | string | query | Sì |  |
| sso | string | query | No |  |
| includeUserInfo | string | query | No | Se impostato, restituisce gli utenti per ogni react id (avatar e nomi utente). Viene accettato solo "public", che omette i profili privati. |

## Risposta

Restituisce: `GetV2PageReacts`

## Esempio

[inline-code-attrs-start title = 'Esempio di getV2PageReacts'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';

final api_instance = PublicApi();
final tenantId = tenantId_example; // String | 
final urlId = urlId_example; // String | 
final sso = sso_example; // String | 
final includeUserInfo = ; // PageReactIncludeUserInfo | Se impostato, restituisce gli utenti per ogni react id (avatar e nomi utente). Viene accettato solo \"public\", che omette i profili privati.

try {
    final result = api_instance.getV2PageReacts(tenantId, urlId, GetV2PageReactsOptions(sso: sso, includeUserInfo: includeUserInfo));
    print(result);
} catch (e) {
    print('Exception when calling PublicApi->getV2PageReacts: $e\n');
}
[inline-code-end]