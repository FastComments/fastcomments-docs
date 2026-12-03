## Parameters

| Naam | Type | Locatie | Verplicht | Beschrijving |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja | De tenant waarvoor audit logs gelezen moeten worden. |
| limit | integer | query | Nee | Hoeveel logs er teruggegeven moeten worden. Maximaal 10000, standaard 1000. |
| skip | integer | query | Nee | Hoeveel logs er overgeslagen moeten worden, voor paginering. |
| order | string | query | Nee | Sorteerrichting op de gebeurtenistijd. Standaard DESC (nieuwste eerst). |
| after | integer | query | Nee |  |
| before | integer | query | Nee |  |
| username | string | query | Nee | Alleen gebeurtenissen teruggeven die door deze gebruikersnaam zijn uitgevoerd. |
| ip | string | query | Nee | Alleen gebeurtenissen van dit IP-adres teruggeven. |
| crudType | string | query | Nee | Alleen gebeurtenissen van dit type teruggeven: c, r, u, d, of login. |
| resourceName | string | query | Nee | Alleen gebeurtenissen voor deze resource teruggeven, bijv. User of Moderator. |
| targetId | string | query | Nee | Alleen gebeurtenissen teruggeven waarvan het getroffen object dit id heeft. |
| target | string | query | Nee | Hoofdletterongevoelige substring-match op het label van het getroffen object, bijv. een gebruikersnaam of e-mailadres. |
| includeManagedTenants | boolean | query | Nee | Ook gebeurtenissen teruggeven van tenants die deze tenant beheert. |

## Response

Geeft terug: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_audit_logs_response.rb)

## Voorbeeld

[inline-code-attrs-start title = 'get_audit_logs Voorbeeld'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# setup authorization
FastCommentsClient.configure do |config|
  # Configure API key authorization: api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # Uncomment the following line to set a prefix for the API key, e.g. 'Bearer' (defaults to nil)
  # config.api_key_prefix['x-api-key'] = 'Bearer'
end

api_instance = FastCommentsClient::DefaultApi.new
tenant_id = 'tenant_id_example' # String | De tenant waarvoor audit logs gelezen moeten worden.
opts = {
  limit: 56, # Integer | Hoeveel logs er teruggegeven moeten worden. Maximaal 10000, standaard 1000.
  skip: 56, # Integer | Hoeveel logs er overgeslagen moeten worden, voor paginering.
  order: FastCommentsClient::SORTDIR::ASC, # SORTDIR | Sorteerrichting op de gebeurtenistijd. Standaard DESC (nieuwste eerst).
  after: 789, # Integer | 
  before: 789, # Integer | 
  username: 'username_example', # String | Alleen gebeurtenissen teruggeven die door deze gebruikersnaam zijn uitgevoerd.
  ip: 'ip_example', # String | Alleen gebeurtenissen van dit IP-adres teruggeven.
  crud_type: 'crud_type_example', # String | Alleen gebeurtenissen van dit type teruggeven: c, r, u, d, of login.
  resource_name: 'resource_name_example', # String | Alleen gebeurtenissen voor deze resource teruggeven, bijv. User of Moderator.
  target_id: 'target_id_example', # String | Alleen gebeurtenissen teruggeven waarvan het getroffen object dit id heeft.
  target: 'target_example', # String | Hoofdletterongevoelige substring-match op het label van het getroffen object, bijv. een gebruikersnaam of e-mailadres.
  include_managed_tenants: true # Boolean | Ook gebeurtenissen teruggeven van tenants die deze tenant beheert.
}

begin
  
  result = api_instance.get_audit_logs(tenant_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->get_audit_logs: #{e}"
end
[inline-code-end]