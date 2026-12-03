## Parametry

| Nazwa | Typ | Lokalizacja | Wymagany | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Tak | Dzierżawca, dla którego mają zostać odczytane dzienniki audytu. |
| limit | integer | query | Nie | Ile dzienników zwrócić. Maksymalnie 10000, domyślnie 1000. |
| skip | integer | query | Nie | Ile dzienników pominąć, dla stronicowania. |
| order | string | query | Nie | Kierunek sortowania według czasu zdarzenia. Domyślnie DESC (od najnowszych). |
| after | integer | query | Nie |  |
| before | integer | query | Nie |  |
| username | string | query | Nie | Zwróć tylko zdarzenia wykonane przez tego użytkownika. |
| ip | string | query | Nie | Zwróć tylko zdarzenia z tego adresu IP. |
| crudType | string | query | Nie | Zwróć tylko zdarzenia tego typu: c, r, u, d lub login. |
| resourceName | string | query | Nie | Zwróć tylko zdarzenia dla tego zasobu, np. User lub Moderator. |
| targetId | string | query | Nie | Zwróć tylko zdarzenia, których dotknięty obiekt ma ten identyfikator. |
| target | string | query | Nie | Dopasowanie podciągu bez rozróżniania wielkości liter w etykiecie dotkniętego obiektu, np. nazwa użytkownika lub adres e-mail. |
| includeManagedTenants | boolean | query | Nie | Zwróć także zdarzenia z dzierżawców zarządzanych przez tego dzierżawcę. |

## Odpowiedź

Zwraca: `GetAuditLogsResponse`

## Przykład

[inline-code-attrs-start title = 'Przykład getAuditLogs'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | Dzierżawca, dla którego mają zostać odczytane dzienniki audytu.
final limit = 56; // int | Ile dzienników zwrócić. Maksymalnie 10000, domyślnie 1000.
final skip = 56; // int | Ile dzienników pominąć, dla stronicowania.
final order = ; // SORTDIR | Kierunek sortowania według czasu zdarzenia. Domyślnie DESC (od najnowszych).
final after = 789; // int | 
final before = 789; // int | 
final username = username_example; // String | Zwróć tylko zdarzenia wykonane przez tego użytkownika.
final ip = ip_example; // String | Zwróć tylko zdarzenia z tego adresu IP.
final crudType = crudType_example; // String | Zwróć tylko zdarzenia tego typu: c, r, u, d lub login.
final resourceName = resourceName_example; // String | Zwróć tylko zdarzenia dla tego zasobu, np. User lub Moderator.
final targetId = targetId_example; // String | Zwróć tylko zdarzenia, których dotknięty obiekt ma ten identyfikator.
final target = target_example; // String | Dopasowanie podciągu bez rozróżniania wielkości liter w etykiecie dotkniętego obiektu, np. nazwa użytkownika lub adres e-mail.
final includeManagedTenants = true; // bool | Zwróć także zdarzenia z dzierżawców zarządzanych przez tego dzierżawcę.

try {
    final result = api_instance.getAuditLogs(tenantId, GetAuditLogsOptions(limit: limit, skip: skip, order: order, after: after, before: before, username: username, ip: ip, crudType: crudType, resourceName: resourceName, targetId: targetId, target: target, includeManagedTenants: includeManagedTenants));
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getAuditLogs: $e\n');
}
[inline-code-end]