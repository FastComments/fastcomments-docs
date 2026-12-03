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
| target | string | query | Nein | Groß-/Kleinschreibung-unabhängige Teilstring-Übereinstimmung mit dem Label des betroffenen Objekts, z. B. ein Benutzername oder eine E-Mail. |
| includeManagedTenants | boolean | query | Nein | Auch Ereignisse von Tenants zurückgeben, die dieser Tenant verwaltet. |

## Antwort

Gibt zurück: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_audit_logs_response.rb)

## Beispiel

[inline-code-attrs-start title = 'get_audit_logs Beispiel'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# Autorisierung einrichten
FastCommentsClient.configure do |config|
  # API-Schlüssel-Autorisierung konfigurieren: api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # Die folgende Zeile auskommentieren, um ein Präfix für den API-Schlüssel festzulegen, z. B. 'Bearer' (Standardwert ist nil)
  # config.api_key_prefix['x-api-key'] = 'Bearer'
end

api_instance = FastCommentsClient::DefaultApi.new
tenant_id = 'tenant_id_example' # String | Der Tenant, für den Audit-Logs gelesen werden sollen.
opts = {
  limit: 56, # Integer | Wie viele Logs zurückgegeben werden sollen. Maximal 10000, Standardwert 1000.
  skip: 56, # Integer | Wie viele Logs übersprungen werden sollen, für die Paginierung.
  order: FastCommentsClient::SORTDIR::ASC, # SORTDIR | Sortierrichtung nach der Ereigniszeit. Standardwert ist DESC (neueste zuerst).
  after: 789, # Integer | 
  before: 789, # Integer | 
  username: 'username_example', # String | Nur Ereignisse zurückgeben, die von diesem Benutzernamen durchgeführt wurden.
  ip: 'ip_example', # String | Nur Ereignisse von dieser IP-Adresse zurückgeben.
  crud_type: 'crud_type_example', # String | Nur Ereignisse dieses Typs zurückgeben: c, r, u, d oder login.
  resource_name: 'resource_name_example', # String | Nur Ereignisse für diese Ressource zurückgeben, z. B. User oder Moderator.
  target_id: 'target_id_example', # String | Nur Ereignisse zurückgeben, deren betroffenes Objekt diese ID hat.
  target: 'target_example', # String | Groß-/Kleinschreibung-unabhängige Teilstring-Übereinstimmung mit dem Label des betroffenen Objekts, z. B. ein Benutzername oder eine E-Mail.
  include_managed_tenants: true # Boolean | Auch Ereignisse von Tenants zurückgeben, die dieser Tenant verwaltet.
}

begin
  
  result = api_instance.get_audit_logs(tenant_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->get_audit_logs: #{e}"
end
[inline-code-end]