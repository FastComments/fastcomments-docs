## Parameter

| Name | Typ | Ort | Erforderlich | Beschreibung |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja | Der Tenant, für den Audit-Logs gelesen werden sollen. |
| limit | integer | query | Nein | Wie viele Logs zurückgegeben werden sollen. Maximal 10000, Standardwert 1000. |
| skip | integer | query | Nein | Wie viele Logs übersprungen werden sollen, für die Paginierung. |
| order | string | query | Nein | Sortierrichtung nach der Ereigniszeit. Standardwert ist DESC (neueste zuerst). |
| after | integer | query | Nein |  |
| before | integer | query | Nein |  |
| username | string | query | Nein | Nur Ereignisse zurückgeben, die von diesem Benutzernamen durchgeführt wurden. |
| ip | string | query | Nein | Nur Ereignisse von dieser IP-Adresse zurückgeben. |
| crudType | string | query | Nein | Nur Ereignisse dieses Typs zurückgeben: c, r, u, d oder login. |
| resourceName | string | query | Nein | Nur Ereignisse für diese Ressource zurückgeben, z. B. User oder Moderator. |
| targetId | string | query | Nein | Nur Ereignisse zurückgeben, deren betroffenes Objekt diese ID hat. |
| target | string | query | Nein | Groß-/Kleinschreibungsunabhängige Teilzeichenfolgenübereinstimmung mit dem Label des betroffenen Objekts, z. B. ein Benutzername oder eine E-Mail. |
| includeManagedTenants | boolean | query | Nein | Auch Ereignisse von Tenants zurückgeben, die dieser Tenant verwaltet. |

## Antwort

Gibt zurück: `GetAuditLogsResponse`

## Beispiel

[inline-code-attrs-start title = 'getAuditLogs Beispiel'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | Der Tenant, für den Audit-Logs gelesen werden sollen.
final limit = 56; // int | Wie viele Logs zurückgegeben werden sollen. Maximal 10000, Standardwert 1000.
final skip = 56; // int | Wie viele Logs übersprungen werden sollen, für die Paginierung.
final order = ; // SORTDIR | Sortierrichtung nach der Ereigniszeit. Standardwert ist DESC (neueste zuerst).
final after = 789; // int | 
final before = 789; // int | 
final username = username_example; // String | Nur Ereignisse zurückgeben, die von diesem Benutzernamen durchgeführt wurden.
final ip = ip_example; // String | Nur Ereignisse von dieser IP-Adresse zurückgeben.
final crudType = crudType_example; // String | Nur Ereignisse dieses Typs zurückgeben: c, r, u, d oder login.
final resourceName = resourceName_example; // String | Nur Ereignisse für diese Ressource zurückgeben, z. B. User oder Moderator.
final targetId = targetId_example; // String | Nur Ereignisse zurückgeben, deren betroffenes Objekt diese ID hat.
final target = target_example; // String | Groß-/Kleinschreibungsunabhängige Teilzeichenfolgenübereinstimmung mit dem Label des betroffenen Objekts, z. B. ein Benutzername oder eine E-Mail.
final includeManagedTenants = true; // bool | Auch Ereignisse von Tenants zurückgeben, die dieser Tenant verwaltet.

try {
    final result = api_instance.getAuditLogs(tenantId, GetAuditLogsOptions(limit: limit, skip: skip, order: order, after: after, before: before, username: username, ip: ip, crudType: crudType, resourceName: resourceName, targetId: targetId, target: target, includeManagedTenants: includeManagedTenants));
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getAuditLogs: $e\n');
}
[inline-code-end]