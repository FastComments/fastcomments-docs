## Parametri

| Naziv | Tip | Lokacija | Obavezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Da | Tenant za koji se čitaju audit logovi. |
| limit | integer | query | Ne | Koliko logova vratiti. Maksimum 10000, podrazumevano 1000. |
| skip | integer | query | Ne | Koliko logova preskočiti, za straničenje. |
| order | string | query | Ne | Smer sortiranja po vremenu događaja. Podrazumevano DESC (prvo najnoviji). |
| after | integer | query | Ne |  |
| before | integer | query | Ne |  |
| username | string | query | Ne | Vratiti samo događaje koje je izvršio ovaj korisnik. |
| ip | string | query | Ne | Vratiti samo događaje sa ove IP adrese. |
| crudType | string | query | Ne | Vratiti samo događaje ovog tipa: c, r, u, d ili login. |
| resourceName | string | query | Ne | Vratiti samo događaje za ovaj resurs, npr. User ili Moderator. |
| targetId | string | query | Ne | Vratiti samo događaje čiji pogođeni objekat ima ovaj id. |
| target | string | query | Ne | Pretraga podniza bez razlikovanja velikih i malih slova na oznaci pogođenog objekta, npr. korisničko ime ili email. |
| includeManagedTenants | boolean | query | Ne | Vratiti i događaje iz tenanta koje ovaj tenant upravlja. |

## Odgovor

Vraća: `GetAuditLogsResponse`

## Primer

[inline-code-attrs-start title = 'getAuditLogs Primer'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | The tenant to read audit logs for.
final limit = 56; // int | How many logs to return. Max 10000, defaults to 1000.
final skip = 56; // int | How many logs to skip, for paging.
final order = ; // SORTDIR | Sort direction on the event time. Defaults to DESC (newest first).
final after = 789; // int | 
final before = 789; // int | 
final username = username_example; // String | Only return events performed by this username.
final ip = ip_example; // String | Only return events from this IP address.
final crudType = crudType_example; // String | Only return events of this type: c, r, u, d, or login.
final resourceName = resourceName_example; // String | Only return events for this resource, e.g. User or Moderator.
final targetId = targetId_example; // String | Only return events whose affected object has this id.
final target = target_example; // String | Case-insensitive substring match on the affected object's label, e.g. a username or email.
final includeManagedTenants = true; // bool | Also return events from tenants this tenant manages.

try {
    final result = api_instance.getAuditLogs(tenantId, GetAuditLogsOptions(limit: limit, skip: skip, order: order, after: after, before: before, username: username, ip: ip, crudType: crudType, resourceName: resourceName, targetId: targetId, target: target, includeManagedTenants: includeManagedTenants));
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getAuditLogs: $e\n');
}
[inline-code-end]