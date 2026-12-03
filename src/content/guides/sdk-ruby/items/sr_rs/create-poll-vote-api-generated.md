Гласајте на анкети или преместите постојећи глас на другу опцију. Гласач може имати највише један глас по
анкети, тако да поновно позивање за истог гласача премешта његов глас уместо да додаје нови.

Ово поштује подешавања анкете сајта: ако је гласање ограничено само на пријављене кориснике, глас са само
anonUserId се одбија, а анонимни гласови су ограничени по IP адреси по анкети.

## Параметри

| Назив | Тип | Локација | Обавезно | Опис |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да |  |

## Одговор

Враћа: [`CreatePollVoteResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/create_poll_vote_response.rb)

## Пример

[inline-code-attrs-start title = 'create_poll_vote пример'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# подешавање ауторизације
FastCommentsClient.configure do |config|
  # Конфигуриши API key ауторизацију: api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # Откоментаришите следећу линију да бисте поставили префикс за API key, нпр. 'Bearer' (подразумевано nil)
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