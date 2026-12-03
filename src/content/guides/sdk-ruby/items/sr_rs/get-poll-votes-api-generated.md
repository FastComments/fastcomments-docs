Појединачни гласови иза укупних резултата једне анкете, од најстаријих ка најновијим.

Анкета припада коментару, тако да се гласови увек читају за једну анкету истовремено - commentId је обавезан. Тиме сваки упит остаје на индексима које колекција већ има.

Поштује приватност анкете: гласови анонимне анкете се не могу читати (poll-anonymous), ни овде ни по id-у.

## Параметри

| Назив | Тип | Локација | Обавезан | Опис |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да |  |
| commentId | string | query | Да |  |
| voterId | string | query | Не |  |
| optionId | string | query | Не |  |
| skip | integer | query | Не |  |

## Одговор

Враћа: [`GetPollVotesResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_poll_votes_response.rb)

## Пример

[inline-code-attrs-start title = 'get_poll_votes пример'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# подешавање ауторизације
FastCommentsClient.configure do |config|
  # Конфигуриши API key ауторизацију: api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # Откоментариши следећу линију да поставиш префикс за API key, нпр. 'Bearer' (подразумевано nil)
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