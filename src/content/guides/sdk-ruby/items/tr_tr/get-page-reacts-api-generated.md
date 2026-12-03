Bir sayfa için özel tepki sayıları, isteğe bağlı olarak tepki veren kullanıcılarla birlikte.

## Parametreler

| Ad | Tür | Konum | Zorunlu | Açıklama |
|------|------|----------|----------|-------------|
| tenantId | string | query | Evet |  |
| urlId | string | query | Evet |  |
| includeUserInfo | string | query | Hayır | "public" özel profilli kullanıcıları hariç tutar, "include-private" onları dahil eder. |

## Yanıt

Döndürür: [`GetPageReactsAPIResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_page_reacts_api_response.rb)

## Örnek

[inline-code-attrs-start title = 'get_page_reacts Örneği'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# yetkilendirme kurulumu
FastCommentsClient.configure do |config|
  # API anahtarı yetkilendirmesini yapılandır: api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # API anahtarı için bir önek ayarlamak üzere aşağıdaki satırın yorumunu kaldırın, örn. 'Bearer' (varsayılan nil)
  # config.api_key_prefix['x-api-key'] = 'Bearer'
end

api_instance = FastCommentsClient::DefaultApi.new
tenant_id = 'tenant_id_example' # String | 
url_id = 'url_id_example' # String | 
opts = {
  include_user_info: FastCommentsClient::PageReactIncludeUserInfo::PUBLIC # PageReactIncludeUserInfo | \"public\" özel profilli kullanıcıları hariç tutar, \"include-private\" onları dahil eder.
}

begin
  
  result = api_instance.get_page_reacts(tenant_id, url_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->get_page_reacts: #{e}"
end
[inline-code-end]