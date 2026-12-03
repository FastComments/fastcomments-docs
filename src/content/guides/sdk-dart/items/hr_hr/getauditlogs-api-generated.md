## Parametri

| Naziv | Vrsta | Lokacija | Obavezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Da | Tenant za koji se čitaju audit zapisnici. |
| limit | integer | query | Ne | Koliko zapisa vratiti. Maksimalno 10000, zadano 1000. |
| skip | integer | query | Ne | Koliko zapisa preskočiti, za paginaciju. |
| order | string | query | Ne | Smjer sortiranja po vremenu događaja. Zadano DESC (najnoviji prvi). |
| after | integer | query | Ne |  |
| before | integer | query | Ne |  |
| username | string | query | Ne | Vrati samo događaje koje je izvršio ovaj korisnik. |
| ip | string | query | Ne | Vrati samo događaje s ove IP adrese. |
| crudType | string | query | Ne | Vrati samo događaje ove vrste: c, r, u, d ili login. |
| resourceName | string | query | Ne | Vrati samo događaje za ovaj resurs, npr. User ili Moderator. |
| targetId | string | query | Ne | Vrati samo događaje čiji pogođeni objekt ima ovaj id. |
| target | string | query | Ne | Pretraga podniza bez razlikovanja velikih i malih slova na oznaci pogođenog objekta, npr. korisničko ime ili e-mail. |
| includeManagedTenants | boolean | query | Ne | Vrati i događaje iz tenanta koje ovaj tenant upravlja. |

## Odgovor

Vraća: `GetAuditLogsResponse`

## Primjer

[inline-code-attrs-start title = 'Primjer za getAuditLogs'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | Tenant za koji se čitaju audit zapisnici.
final limit = 56; // int | Koliko zapisa vratiti. Maksimalno 10000, zadano 1000.
final skip = 56; // int | Koliko zapisa preskočiti, za paginaciju.
final order = ; // SORTDIR | Smjer sortiranja po vremenu događaja. Zadano DESC (najnoviji prvi).
final after = 789; // int | 
final before = 789; // int | 
final username = username_example; // String | Vrati samo događaje koje je izvršio ovaj korisnik.
final ip = ip_example; // String | Vrati samo događaje s ove IP adrese.
final crudType = crudType_example; // String | Vrati samo događaje ove vrste: c, r, u, d ili login.
final resourceName = resourceName_example; // String | Vrati samo događaje za ovaj resurs, npr. User ili Moderator.
final targetId = targetId_example; // String | Vrati samo događaje čiji pogođeni objekt ima ovaj id.
final target = target_example; // String | Pretraga podniza bez razlikovanja velikih i malih slova na oznaci pogođenog objekta, npr. korisničko ime ili e-mail.
final includeManagedTenants = true; // bool | Vrati i događaje iz tenanta koje ovaj tenant upravlja.

try {
    final result = api_instance.getAuditLogs(tenantId, GetAuditLogsOptions(limit: limit, skip: skip, order: order, after: after, before: before, username: username, ip: ip, crudType: crudType, resourceName: resourceName, targetId: targetId, target: target, includeManagedTenants: includeManagedTenants));
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getAuditLogs: $e\n');
}
[inline-code-end]