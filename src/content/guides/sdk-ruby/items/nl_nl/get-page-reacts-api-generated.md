Aangepaste react-tellingen voor een pagina, optioneel met de gebruikers die hebben gereageerd.

## Parameters

| Naam | Type | Locatie | Verplicht | Beschrijving |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja |  |
| urlId | string | query | Ja |  |
| includeUserInfo | string | query | Nee | "public" laat gebruikers met privéprofielen weg, "include-private" voegt ze toe. |

## Response

Geeft terug: [`GetPageReactsAPIResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_page_reacts_api_response.rb)

## Voorbeeld

[inline-code-attrs-start title = 'get_page_reacts Voorbeeld'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# autorisatie instellen
FastCommentsClient.configure do |config|
  # Configureer API key autorisatie: api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # Haal de commentaartekens weg op de volgende regel om een prefix voor de API key in te stellen, bijv. 'Bearer' (standaard nil)
  # config.api_key_prefix['x-api-key'] = 'Bearer'
end

api_instance = FastCommentsClient::DefaultApi.new
tenant_id = 'tenant_id_example' # String | 
url_id = 'url_id_example' # String | 
opts = {
  include_user_info: FastCommentsClient::PageReactIncludeUserInfo::PUBLIC # PageReactIncludeUserInfo | \"public\" laat gebruikers met privéprofielen weg, \"include-private\" voegt ze toe.
}

begin
  
  result = api_instance.get_page_reacts(tenant_id, url_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->get_page_reacts: #{e}"
end
[inline-code-end]