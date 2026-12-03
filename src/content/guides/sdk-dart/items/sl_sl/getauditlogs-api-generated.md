## Parametri

| Ime | Vrsta | Lokacija | Obvezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Da | Najemnik, za katerega želimo prebrati revizijske dnevnike. |
| limit | integer | query | Ne | Koliko dnevnikov vrniti. Največ 10000, privzeto 1000. |
| skip | integer | query | Ne | Koliko dnevnikov preskočiti, za straničenje. |
| order | string | query | Ne | Smer razvrščanja po času dogodka. Privzeto DESC (najnovejši najprej). |
| after | integer | query | Ne |  |
| before | integer | query | Ne |  |
| username | string | query | Ne | Vrni samo dogodke, ki jih je izvedel ta uporabnik. |
| ip | string | query | Ne | Vrni samo dogodke s tega IP-naslova. |
| crudType | string | query | Ne | Vrni samo dogodke te vrste: c, r, u, d ali login. |
| resourceName | string | query | Ne | Vrni samo dogodke za ta vir, npr. User ali Moderator. |
| targetId | string | query | Ne | Vrni samo dogodke, kjer ima prizadeti objekt ta id. |
| target | string | query | Ne | Neobčutljiva na velikost črk ujemanje podniza na oznaki prizadetega objekta, npr. uporabniško ime ali e-pošta. |
| includeManagedTenants | boolean | query | Ne | Vrni tudi dogodke iz najemnikov, ki jih ta najemnik upravlja. |

## Odgovor

Vrne: `GetAuditLogsResponse`

## Primer

[inline-code-attrs-start title = 'Primer getAuditLogs'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | Najemnik, za katerega želimo prebrati revizijske dnevnike.
final limit = 56; // int | Koliko dnevnikov vrniti. Največ 10000, privzeto 1000.
final skip = 56; // int | Koliko dnevnikov preskočiti, za straničenje.
final order = ; // SORTDIR | Smer razvrščanja po času dogodka. Privzeto DESC (najnovejši najprej).
final after = 789; // int | 
final before = 789; // int | 
final username = username_example; // String | Vrni samo dogodke, ki jih je izvedel ta uporabnik.
final ip = ip_example; // String | Vrni samo dogodke s tega IP-naslova.
final crudType = crudType_example; // String | Vrni samo dogodke te vrste: c, r, u, d ali login.
final resourceName = resourceName_example; // String | Vrni samo dogodke za ta vir, npr. User ali Moderator.
final targetId = targetId_example; // String | Vrni samo dogodke, kjer ima prizadeti objekt ta id.
final target = target_example; // String | Neobčutljiva na velikost črk ujemanje podniza na oznaki prizadetega objekta, npr. uporabniško ime ali e-pošta.
final includeManagedTenants = true; // bool | Vrni tudi dogodke iz najemnikov, ki jih ta najemnik upravlja.

try {
    final result = api_instance.getAuditLogs(tenantId, GetAuditLogsOptions(limit: limit, skip: skip, order: order, after: after, before: before, username: username, ip: ip, crudType: crudType, resourceName: resourceName, targetId: targetId, target: target, includeManagedTenants: includeManagedTenants));
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getAuditLogs: $e\n');
}
[inline-code-end]