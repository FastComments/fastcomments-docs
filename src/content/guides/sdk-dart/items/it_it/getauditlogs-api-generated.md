## Parametri

| Nome | Tipo | Posizione | Obbligatorio | Descrizione |
|------|------|----------|----------|-------------|
| tenantId | string | query | Sì | Il tenant per cui leggere i log di audit. |
| limit | integer | query | No | Quanti log restituire. Massimo 10000, predefinito 1000. |
| skip | integer | query | No | Quanti log saltare, per la paginazione. |
| order | string | query | No | Direzione di ordinamento sul tempo dell'evento. Predefinito DESC (dal più recente). |
| after | integer | query | No |  |
| before | integer | query | No |  |
| username | string | query | No | Restituire solo gli eventi eseguiti da questo nome utente. |
| ip | string | query | No | Restituire solo gli eventi provenienti da questo indirizzo IP. |
| crudType | string | query | No | Restituire solo gli eventi di questo tipo: c, r, u, d o login. |
| resourceName | string | query | No | Restituire solo gli eventi per questa risorsa, ad es. User o Moderator. |
| targetId | string | query | No | Restituire solo gli eventi il cui oggetto interessato ha questo id. |
| target | string | query | No | Corrispondenza di sottostringa senza distinzione tra maiuscole e minuscole sull'etichetta dell'oggetto interessato, ad es. un nome utente o un'email. |
| includeManagedTenants | boolean | query | No | Restituire anche gli eventi dei tenant gestiti da questo tenant. |

## Risposta

Restituisce: `GetAuditLogsResponse`

## Esempio

[inline-code-attrs-start title = 'Esempio di getAuditLogs'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | Il tenant per cui leggere i log di audit.
final limit = 56; // int | Quanti log restituire. Massimo 10000, predefinito 1000.
final skip = 56; // int | Quanti log saltare, per la paginazione.
final order = ; // SORTDIR | Direzione di ordinamento sul tempo dell'evento. Predefinito DESC (dal più recente).
final after = 789; // int | 
final before = 789; // int | 
final username = username_example; // String | Restituire solo gli eventi eseguiti da questo nome utente.
final ip = ip_example; // String | Restituire solo gli eventi provenienti da questo indirizzo IP.
final crudType = crudType_example; // String | Restituire solo gli eventi di questo tipo: c, r, u, d o login.
final resourceName = resourceName_example; // String | Restituire solo gli eventi per questa risorsa, ad es. User o Moderator.
final targetId = targetId_example; // String | Restituire solo gli eventi il cui oggetto interessato ha questo id.
final target = target_example; // String | Corrispondenza di sottostringa senza distinzione tra maiuscole e minuscole sull'etichetta dell'oggetto interessato, ad es. un nome utente o un'email.
final includeManagedTenants = true; // bool | Restituire anche gli eventi dei tenant gestiti da questo tenant.

try {
    final result = api_instance.getAuditLogs(tenantId, GetAuditLogsOptions(limit: limit, skip: skip, order: order, after: after, before: before, username: username, ip: ip, crudType: crudType, resourceName: resourceName, targetId: targetId, target: target, includeManagedTenants: includeManagedTenants));
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getAuditLogs: $e\n');
}
[inline-code-end]