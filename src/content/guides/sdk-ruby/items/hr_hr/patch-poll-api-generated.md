Uredite anketu na mjestu, zadržavajući njezine rezultate: promijenite pitanje, preimenujte opciju, zatvorite ili ponovno otvorite anketu,
ili promijenite tko može vidjeti glasače. Opcije se adresiraju pomoću id - za dodavanje, uklanjanje ili preuređivanje, pošaljite PUT s cijelim popisom.

## Parametri

| Naziv | Vrsta | Lokacija | Obavezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Da |  |
| commentId | string | path | Da |  |

## Odgovor

Vraća: [`SavePollResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/save_poll_response.rb)

## Primjer

[inline-code-attrs-start title = 'patch_poll Primjer'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# postavljanje autorizacije
FastCommentsClient.configure do |config|
  # Konfigurirajte API ključ autorizaciju: api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # Otkomentirajte sljedeći redak za postavljanje prefiksa za API ključ, npr. 'Bearer' (zadano je nil)
  # config.api_key_prefix['x-api-key'] = 'Bearer'
end

api_instance = FastCommentsClient::DefaultApi.new
tenant_id = 'tenant_id_example' # String | 
comment_id = 'comment_id_example' # String | 
comment_poll_patch = FastCommentsClient::CommentPollPatch.new # CommentPollPatch | 

begin
  
  result = api_instance.patch_poll(tenant_id, comment_id, comment_poll_patch)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->patch_poll: #{e}"
end
[inline-code-end]