## Parameters

| Naam | Type | Locatie | Verplicht | Beschrijving |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja | De tenant waarvoor auditlogs gelezen moeten worden. |
| limit | integer | query | Nee | Hoeveel logs er teruggegeven moeten worden. Maximaal 10000, standaard 1000. |
| skip | integer | query | Nee | Hoeveel logs er overgeslagen moeten worden, voor paginering. |
| order | string | query | Nee | Sorteerrichting op de gebeurtenistijd. Standaard DESC (nieuwste eerst). |
| after | integer | query | Nee |  |
| before | integer | query | Nee |  |
| username | string | query | Nee | Geef alleen gebeurtenissen terug die door deze gebruikersnaam zijn uitgevoerd. |
| ip | string | query | Nee | Geef alleen gebeurtenissen terug vanaf dit IP-adres. |
| crudType | string | query | Nee | Geef alleen gebeurtenissen van dit type terug: c, r, u, d, of login. |
| resourceName | string | query | Nee | Geef alleen gebeurtenissen terug voor deze resource, bijv. User of Moderator. |
| targetId | string | query | Nee | Geef alleen gebeurtenissen terug waarvan het betreffende object deze id heeft. |
| target | string | query | Nee | Hoofdletterongevoelige subtekenreeksvergelijking op het label van het betreffende object, bijv. een gebruikersnaam of e-mailadres. |
| includeManagedTenants | boolean | query | Nee | Geef ook gebeurtenissen terug van tenants die deze tenant beheert. |

## Response

Geeft terug: `GetAuditLogsResponse`

## Voorbeeld

[inline-code-attrs-start title = 'getAuditLogs Voorbeeld'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | De tenant waarvoor auditlogs gelezen moeten worden.
final limit = 56; // int | Hoeveel logs er teruggegeven moeten worden. Maximaal 10000, standaard 1000.
final skip = 56; // int | Hoeveel logs er overgeslagen moeten worden, voor paginering.
final order = ; // SORTDIR | Sorteerrichting op de gebeurtenistijd. Standaard DESC (nieuwste eerst).
final after = 789; // int | 
final before = 789; // int | 
final username = username_example; // String | Geef alleen gebeurtenissen terug die door deze gebruikersnaam zijn uitgevoerd.
final ip = ip_example; // String | Geef alleen gebeurtenissen terug vanaf dit IP-adres.
final crudType = crudType_example; // String | Geef alleen gebeurtenissen van dit type terug: c, r, u, d, of login.
final resourceName = resourceName_example; // String | Geef alleen gebeurtenissen terug voor deze resource, bijv. User of Moderator.
final targetId = targetId_example; // String | Geef alleen gebeurtenissen terug waarvan het betreffende object deze id heeft.
final target = target_example; // String | Hoofdletterongevoelige subtekenreeksvergelijking op het label van het betreffende object, bijv. een gebruikersnaam of e-mailadres.
final includeManagedTenants = true; // bool | Geef ook gebeurtenissen terug van tenants die deze tenant beheert.

try {
    final result = api_instance.getAuditLogs(tenantId, GetAuditLogsOptions(limit: limit, skip: skip, order: order, after: after, before: before, username: username, ip: ip, crudType: crudType, resourceName: resourceName, targetId: targetId, target: target, includeManagedTenants: includeManagedTenants));
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getAuditLogs: $e\n');
}
[inline-code-end]