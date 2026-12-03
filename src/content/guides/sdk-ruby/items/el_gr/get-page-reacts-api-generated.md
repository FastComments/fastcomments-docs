Προσαρμοσμένες μετρήσεις αντιδράσεων για μια σελίδα, προαιρετικά με τους χρήστες που αντέδρασαν.

## Παράμετροι

| Όνομα | Τύπος | Τοποθεσία | Απαιτείται | Περιγραφή |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ναι |  |
| urlId | string | query | Ναι |  |
| includeUserInfo | string | query | Όχι | Το "public" παραλείπει τους χρήστες με ιδιωτικά προφίλ, το "include-private" τους συμπεριλαμβάνει. |

## Απάντηση

Επιστρέφει: [`GetPageReactsAPIResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_page_reacts_api_response.rb)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα get_page_reacts'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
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
tenant_id = 'tenant_id_example' # String | 
url_id = 'url_id_example' # String | 
opts = {
  include_user_info: FastCommentsClient::PageReactIncludeUserInfo::PUBLIC # PageReactIncludeUserInfo | Το \"public\" παραλείπει τους χρήστες με ιδιωτικά προφίλ, το \"include-private\" τους συμπεριλαμβάνει.
}

begin
  
  result = api_instance.get_page_reacts(tenant_id, url_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->get_page_reacts: #{e}"
end
[inline-code-end]