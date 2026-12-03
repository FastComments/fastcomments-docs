Priložite anketu komentaru ili postavite cijelo stanje ankete koju već ima.

Opcije se podudaraju prema id: opcija poslana s id postojeće opcije zadržava svoje glasove (i preuzima novi
naziv i poziciju), opcija poslana bez id se dodaje, a postojeće opcije izostavljene s popisa uklanjaju se
zajedno s glasovima danima na njima.

Ako na anketi koja ima glasove ne zadržite nijedan id postojeće opcije, svi se glasovi brišu, pa je za to potrebno replaceVotes=true.

## Parametri

| Naziv | Tip | Lokacija | Obavezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Da |  |
| commentId | string | path | Da |  |
| replaceVotes | boolean | query | Ne |  |

## Odgovor

Vraća: [`SavePollResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/save_poll_response.rb)

## Primjer

[inline-code-attrs-start title = 'put_poll Primjer'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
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