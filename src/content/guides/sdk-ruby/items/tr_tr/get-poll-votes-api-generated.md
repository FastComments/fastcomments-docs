Bir anketin toplamlarının ardındaki bireysel oylar, eskiden yeniye doğru.

Bir anket bir yoruma aittir, bu nedenle oylar her zaman tek seferde bir anket okunarak alınır - commentId zorunludur. Bu, her sorguyu koleksiyonun zaten sahip olduğu indeksler üzerinde tutar.

Anketin gizliliğine uyar: anonim bir anketin oyları okunamaz (poll-anonymous), ne burada ne de id ile.

## Parametreler

| Ad | Tür | Konum | Zorunlu | Açıklama |
|------|------|----------|----------|-------------|
| tenantId | string | query | Evet |  |
| commentId | string | query | Evet |  |
| voterId | string | query | Hayır |  |
| optionId | string | query | Hayır |  |
| skip | integer | query | Hayır |  |

## Yanıt

Döndürür: [`GetPollVotesResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_poll_votes_response.rb)

## Örnek

[inline-code-attrs-start title = 'get_poll_votes Örneği'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# yetkilendirmeyi ayarla
FastCommentsClient.configure do |config|
  # API key yetkilendirmesini yapılandır: api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # API anahtarı için bir önek ayarlamak üzere aşağıdaki satırın yorumunu kaldırın, örn. 'Bearer' (varsayılan nil)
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