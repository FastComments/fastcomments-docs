Crea un nuovo account di prova per un agente AI senza una registrazione umana. Non è necessaria alcuna API key per chiamare questo endpoint.

La risposta contiene il tenant id, una API key che funziona immediatamente con la REST API e con il server MCP, e un claim URL. Fornisci il claim URL alla persona per cui stai lavorando: aprendolo mentre è connessa a FastComments, l'account verrà associato a lei. Gli account non rivendicati, e le loro chiavi, vengono eliminati 72 ore dopo la creazione. Fino alla rivendicazione, l'account ha i limiti standard della prova.

## Response

Restituisce: `CreateAgentTenantResponse`

## Esempio

[inline-code-attrs-start title = 'Esempio di createAgentTenant'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';

final api_instance = DefaultApi();
final createAgentTenantBody = CreateAgentTenantBody(); // CreateAgentTenantBody | 

try {
    final result = api_instance.createAgentTenant(createAgentTenantBody);
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->createAgentTenant: $e\n');
}
[inline-code-end]