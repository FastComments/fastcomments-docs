## Parametre

| Navn | Type | Placering | Påkrævet | Beskrivelse |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja | Den tenant, der skal læses auditlogs for. |
| limit | integer | query | Nej | Hvor mange logs, der skal returneres. Maks. 10000, som standard 1000. |
| skip | integer | query | Nej | Hvor mange logs, der skal springes over, til paginering. |
| order | string | query | Nej | Sorteringsretning på hændelsestidspunktet. Som standard DESC (nyeste først). |
| after | integer | query | Nej |  |
| before | integer | query | Nej |  |
| username | string | query | Nej | Returnér kun hændelser udført af dette brugernavn. |
| ip | string | query | Nej | Returnér kun hændelser fra denne IP-adresse. |
| crudType | string | query | Nej | Returnér kun hændelser af denne type: c, r, u, d eller login. |
| resourceName | string | query | Nej | Returnér kun hændelser for denne ressource, f.eks. User eller Moderator. |
| targetId | string | query | Nej | Returnér kun hændelser, hvis berørte objekt har dette id. |
| target | string | query | Nej | Versal-uafhængig substring-match på det berørte objekts label, f.eks. et brugernavn eller en e-mail. |
| includeManagedTenants | boolean | query | Nej | Returnér også hændelser fra tenants, som denne tenant administrerer. |

## Svar

Returnerer: `GetAuditLogsResponse`

## Eksempel

[inline-code-attrs-start title = 'getAuditLogs Eksempel'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | Den tenant, der skal læses auditlogs for.
final limit = 56; // int | Hvor mange logs, der skal returneres. Maks. 10000, som standard 1000.
final skip = 56; // int | Hvor mange logs, der skal springes over, til paginering.
final order = ; // SORTDIR | Sorteringsretning på hændelsestidspunktet. Som standard DESC (nyeste først).
final after = 789; // int | 
final before = 789; // int | 
final username = username_example; // String | Returnér kun hændelser udført af dette brugernavn.
final ip = ip_example; // String | Returnér kun hændelser fra denne IP-adresse.
final crudType = crudType_example; // String | Returnér kun hændelser af denne type: c, r, u, d eller login.
final resourceName = resourceName_example; // String | Returnér kun hændelser for denne ressource, f.eks. User eller Moderator.
final targetId = targetId_example; // String | Returnér kun hændelser, hvis berørte objekt har dette id.
final target = target_example; // String | Versal-uafhængig substring-match på det berørte objekts label, f.eks. et brugernavn eller en e-mail.
final includeManagedTenants = true; // bool | Returnér også hændelser fra tenants, som denne tenant administrerer.

try {
    final result = api_instance.getAuditLogs(tenantId, GetAuditLogsOptions(limit: limit, skip: skip, order: order, after: after, before: before, username: username, ip: ip, crudType: crudType, resourceName: resourceName, targetId: targetId, target: target, includeManagedTenants: includeManagedTenants));
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getAuditLogs: $e\n');
}
[inline-code-end]