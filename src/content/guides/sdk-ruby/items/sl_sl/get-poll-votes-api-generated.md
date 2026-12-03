Posamezni glasovi za eno anketo, od najstarejših do najnovejših.

Anketa pripada komentarju, zato se glasovi vedno berejo eno anketo naenkrat - commentId je obvezen. To
ohrani vsako poizvedbo na indeksih, ki jih zbirka že ima.

Upošteva zasebnost ankete: glasov anonimne ankete ni mogoče brati (poll-anonymous), niti tukaj niti po id.

## Parametri

| Ime | Vrsta | Lokacija | Obvezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Da |  |
| commentId | string | query | Da |  |
| voterId | string | query | Ne |  |
| optionId | string | query | Ne |  |
| skip | integer | query | Ne |  |

## Odziv

Vrne: [`GetPollVotesResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_poll_votes_response.rb)

## Primer

[inline-code-attrs-start title = 'Primer za get_poll_votes'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# nastavitev avtorizacije
FastCommentsClient.configure do |config|
  # Konfiguriraj avtorizacijo z API ključem: api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # Odkomentiraj naslednjo vrstico za nastavitev predpone API ključa, npr. 'Bearer' (privzeto nil)
  # config.api_key_prefix['x-api-key'] = 'Bearer'
end

api_instance = FastCommentsClient::DefaultApi.new
tenant_id = 'tenant_id_example' # String | 
comment_id = 'comment_id_example' # String | 
opts = {
  voter_id: 'voter_id_example', # String | 
  option_id: 'option_id_example', # String | 
  skip: 56 # Integer | 
}

begin
  
  result = api_instance.get_poll_votes(tenant_id, comment_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->get_poll_votes: #{e}"
end
[inline-code-end]