Прикріпіть опитування до коментаря або встановіть повний стан опитування, яке вже існує.

Варіанти зіставляються за id: варіант, надісланий з id наявного варіанта, зберігає свої голоси (і отримує нову мітку та позицію), варіант без id додається, а наявні варіанти, відсутні у списку, видаляються разом із поданими за них голосами.

Якщо не зберегти жодного наявного id варіанта в опитуванні, що має голоси, усі вони будуть видалені, тому для цього потрібен replaceVotes=true.

## Параметри

| Назва | Тип | Розташування | Обов'язково | Опис |
|------|------|----------|----------|-------------|
| tenantId | string | query | Так |  |
| commentId | string | path | Так |  |
| replaceVotes | boolean | query | Ні |  |

## Відповідь

Повертає: [`SavePollResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/save_poll_response.rb)

## Приклад

[inline-code-attrs-start title = 'Приклад put_poll'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# налаштування авторизації
FastCommentsClient.configure do |config|
  # Налаштування авторизації за API-ключем: api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # Розкоментуйте наступний рядок, щоб встановити префікс для API-ключа, напр. 'Bearer' (за замовчуванням nil)
  # config.api_key_prefix['x-api-key'] = 'Bearer'
end

api_instance = FastCommentsClient::DefaultApi.new
tenant_id = 'tenant_id_example' # String | 
comment_id = 'comment_id_example' # String | 
comment_poll_put_input = FastCommentsClient::CommentPollPutInput.new({question: 'question_example', options: [FastCommentsClient::CommentPollOptionInput.new({label: 'label_example'})]}) # CommentPollPutInput | 
opts = {
  replace_votes: true # Boolean | 
}

begin
  
  result = api_instance.put_poll(tenant_id, comment_id, comment_poll_put_input, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->put_poll: #{e}"
end
[inline-code-end]