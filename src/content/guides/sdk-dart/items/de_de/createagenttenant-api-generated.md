Erstellt ein neues Testkonto für einen KI-Agenten ohne menschliche Registrierung. Es wird kein API-Schlüssel benötigt, um dies aufzurufen.

Die Antwort enthält die Tenant-ID, einen API-Schlüssel, der sofort gegen die REST-API und den
MCP-Server funktioniert, sowie eine Claim-URL. Geben Sie die Claim-URL der Person, für die Sie arbeiten: Wenn sie diese öffnet, während sie bei FastComments angemeldet ist, wird das Konto ihr zugeordnet. Nicht beanspruchte Konten und ihre Schlüssel werden 72 Stunden nach der Erstellung gelöscht. Bis das Konto beansprucht wird, gelten die standardmäßigen Testgrenzen.

## Antwort

Rückgabe: `CreateAgentTenantResponse`

## Beispiel

[inline-code-attrs-start title = 'createAgentTenant Beispiel'; type = ''; isFunctional = false; inline-code-attrs-end]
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