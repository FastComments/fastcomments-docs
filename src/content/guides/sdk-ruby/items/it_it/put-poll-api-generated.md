Collega un sondaggio a un commento, o imposta lo stato completo del sondaggio che possiede già.

Le opzioni vengono abbinate per id: un'opzione inviata con l'id di un'opzione esistente mantiene i suoi voti (e assume la
nuova etichetta e posizione), un'opzione inviata senza id viene aggiunta, e le opzioni esistenti omesse dalla lista
vengono rimosse insieme ai voti espressi su di esse.

Non mantenere nessun id di opzione esistente su un sondaggio che ha voti li cancella tutti, quindi per questo è necessario replaceVotes=true.

## Parametri

| Nome | Tipo | Posizione | Obbligatorio | Descrizione |
|------|------|----------|----------|-------------|
| tenantId | string | query | Sì |  |
| commentId | string | path | Sì |  |
| replaceVotes | boolean | query | No |  |

## Risposta

Restituisce: [`SavePollResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/save_poll_response.rb)

## Esempio

[inline-code-attrs-start title = 'Esempio di put_poll'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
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