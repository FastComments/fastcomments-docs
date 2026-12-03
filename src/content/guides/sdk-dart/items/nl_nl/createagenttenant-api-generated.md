Maakt een nieuw proefaccount aan voor een AI-agent zonder menselijke registratie. Er is geen API-sleutel nodig om dit aan te roepen.

Het antwoord bevat de tenant-id, een API-sleutel die direct werkt tegen de REST API en de
MCP-server, en een claim-URL. Geef de claim-URL aan de mens voor wie u werkt: door deze te openen
terwijl u bent ingelogd bij FastComments wordt het account aan die persoon gekoppeld. Niet-geclaimde
accounts, en hun sleutels, worden 72 uur na aanmaking verwijderd. Tot het geclaimd is, gelden de
standaard proeflimieten voor het account.

## Response

Retourneert: `CreateAgentTenantResponse`

## Voorbeeld

[inline-code-attrs-start title = 'createAgentTenant Voorbeeld'; type = ''; isFunctional = false; inline-code-attrs-end]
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