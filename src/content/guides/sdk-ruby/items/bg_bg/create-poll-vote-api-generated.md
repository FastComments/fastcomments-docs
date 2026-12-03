Записва глас в анкета или премества съществуващ глас към друга опция. Гласоподавател има най-много един глас на
анкета, така че повторно извикване за същия гласоподавател премества гласа му, вместо да добавя нов.

Това спазва настройките на сайта за анкети: ако гласуването е разрешено само за влезли потребители, глас с
само anonUserId се отхвърля, а анонимните гласове са ограничени по честота по IP на анкета.

## Параметри

| Име | Тип | Местоположение | Задължителен | Описание |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да |  |

## Отговор

Връща: [`CreatePollVoteResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/create_poll_vote_response.rb)

## Пример

[inline-code-attrs-start title = 'Пример за create_poll_vote'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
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
create_poll_vote_body = FastCommentsClient::CreatePollVoteBody.new({comment_id: 'comment_id_example', option_id: 'option_id_example'}) # CreatePollVoteBody | 

begin
  
  result = api_instance.create_poll_vote(tenant_id, create_poll_vote_body)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->create_poll_vote: #{e}"
end
[inline-code-end]