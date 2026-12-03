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
| targetId | string | query | Nie | Zwróć tylko zdarzenia, których dotknięty obiekt ma to id. |
| target | string | query | Nie | Dopasowanie podciągu bez rozróżniania wielkości liter w etykiecie dotkniętego obiektu, np. nazwa użytkownika lub e-mail. |
| includeManagedTenants | boolean | query | Nie | Zwróć także zdarzenia z dzierżawców zarządzanych przez tę dzierżawę. |

## Odpowiedź

Zwraca: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_audit_logs_response.rb)

## Przykład

[inline-code-attrs-start title = 'Przykład get_audit_logs'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# konfiguracja autoryzacji
FastCommentsClient.configure do |config|
  # Konfiguracja autoryzacji kluczem API: api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # Odkomentuj poniższą linię, aby ustawić prefiks dla klucza API, np. 'Bearer' (domyślnie nil)
  # config.api_key_prefix['x-api-key'] = 'Bearer'
end

api_instance = FastCommentsClient::DefaultApi.new
tenant_id = 'tenant_id_example' # String | Dzierżawca, dla którego mają zostać odczytane dzienniki audytu.
opts = {
  limit: 56, # Integer | Ile dzienników zwrócić. Maksymalnie 10000, domyślnie 1000.
  skip: 56, # Integer | Ile dzienników pominąć, dla stronicowania.
  order: FastCommentsClient::SORTDIR::ASC, # SORTDIR | Kierunek sortowania według czasu zdarzenia. Domyślnie DESC (od najnowszych).
  after: 789, # Integer | 
  before: 789, # Integer | 
  username: 'username_example', # String | Zwróć tylko zdarzenia wykonane przez tego użytkownika.
  ip: 'ip_example', # String | Zwróć tylko zdarzenia z tego adresu IP.
  crud_type: 'crud_type_example', # String | Zwróć tylko zdarzenia tego typu: c, r, u, d lub login.
  resource_name: 'resource_name_example', # String | Zwróć tylko zdarzenia dla tego zasobu, np. User lub Moderator.
  target_id: 'target_id_example', # String | Zwróć tylko zdarzenia, których dotknięty obiekt ma to id.
  target: 'target_example', # String | Dopasowanie podciągu bez rozróżniania wielkości liter w etykiecie dotkniętego obiektu, np. nazwa użytkownika lub e-mail.
  include_managed_tenants: true # Boolean | Zwróć także zdarzenia z dzierżawców zarządzanych przez tę dzierżawę.
}

begin
  
  result = api_instance.get_audit_logs(tenant_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->get_audit_logs: #{e}"
end
[inline-code-end]