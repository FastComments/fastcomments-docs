Превежда дадените коментари на езика на уиджета. Налично само когато съответното правило за персонализация на уиджета има Comment Translation зададено на Automatic или Manual.

## Параметри

| Име | Тип | Местоположение | Задължителен | Описание |
|------|------|----------|----------|-------------|
| tenantId | string | path | Да |  |
| urlId | string | query | Да |  |
| sso | string | query | Не |  |
| locale | string | query | Не |  |

## Отговор

Връща: [`CommentTranslationsResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/comment_translations_response.rb)

## Пример

[inline-code-attrs-start title = 'Пример за translate_comments'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'

api_instance = FastCommentsClient::PublicApi.new
tenant_id = 'tenant_id_example' # String | 
url_id = 'url_id_example' # String | 
comment_translations_request = FastCommentsClient::CommentTranslationsRequest.new({comment_ids: ['comment_ids_example']}) # CommentTranslationsRequest | 
opts = {
  sso: 'sso_example', # String | 
  locale: 'locale_example' # String | 
}

begin
  
  result = api_instance.translate_comments(tenant_id, url_id, comment_translations_request, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling PublicApi->translate_comments: #{e}"
end
[inline-code-end]