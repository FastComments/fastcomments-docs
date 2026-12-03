## Paramètres

| Nom | Type | Emplacement | Requis | Description |
|------|------|----------|----------|-------------|
| tenantId | string | query | Oui | Le tenant pour lequel lire les journaux d'audit. |
| limit | integer | query | Non | Nombre de journaux à renvoyer. Maximum 10000, 1000 par défaut. |
| skip | integer | query | Non | Nombre de journaux à ignorer, pour la pagination. |
| order | string | query | Non | Sens de tri sur l'heure de l'événement. Par défaut DESC (du plus récent au plus ancien). |
| after | integer | query | Non |  |
| before | integer | query | Non |  |
| username | string | query | Non | Renvoyer uniquement les événements effectués par ce nom d'utilisateur. |
| ip | string | query | Non | Renvoyer uniquement les événements provenant de cette adresse IP. |
| crudType | string | query | Non | Renvoyer uniquement les événements de ce type : c, r, u, d ou login. |
| resourceName | string | query | Non | Renvoyer uniquement les événements pour cette ressource, par exemple User ou Moderator. |
| targetId | string | query | Non | Renvoyer uniquement les événements dont l'objet affecté a cet identifiant. |
| target | string | query | Non | Correspondance de sous-chaîne insensible à la casse sur le libellé de l'objet affecté, par exemple un nom d'utilisateur ou un e-mail. |
| includeManagedTenants | boolean | query | Non | Renvoyer également les événements des tenants gérés par ce tenant. |

## Réponse

Renvoie : `GetAuditLogsResponse`

## Exemple

[inline-code-attrs-start title = 'Exemple getAuditLogs'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | Le tenant pour lequel lire les journaux d'audit.
final limit = 56; // int | Nombre de journaux à renvoyer. Maximum 10000, 1000 par défaut.
final skip = 56; // int | Nombre de journaux à ignorer, pour la pagination.
final order = ; // SORTDIR | Sens de tri sur l'heure de l'événement. Par défaut DESC (du plus récent au plus ancien).
final after = 789; // int | 
final before = 789; // int | 
final username = username_example; // String | Renvoyer uniquement les événements effectués par ce nom d'utilisateur.
final ip = ip_example; // String | Renvoyer uniquement les événements provenant de cette adresse IP.
final crudType = crudType_example; // String | Renvoyer uniquement les événements de ce type : c, r, u, d ou login.
final resourceName = resourceName_example; // String | Renvoyer uniquement les événements pour cette ressource, par exemple User ou Moderator.
final targetId = targetId_example; // String | Renvoyer uniquement les événements dont l'objet affecté a cet identifiant.
final target = target_example; // String | Correspondance de sous-chaîne insensible à la casse sur le libellé de l'objet affecté, par exemple un nom d'utilisateur ou un e-mail.
final includeManagedTenants = true; // bool | Renvoyer également les événements des tenants gérés par ce tenant.

try {
    final result = api_instance.getAuditLogs(tenantId, GetAuditLogsOptions(limit: limit, skip: skip, order: order, after: after, before: before, username: username, ip: ip, crudType: crudType, resourceName: resourceName, targetId: targetId, target: target, includeManagedTenants: includeManagedTenants));
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getAuditLogs: $e\n');
}
[inline-code-end]