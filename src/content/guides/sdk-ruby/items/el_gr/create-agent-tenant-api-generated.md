Δημιουργεί έναν νέο δοκιμαστικό λογαριασμό για έναν AI agent χωρίς ανθρώπινη εγγραφή. Δεν απαιτείται API key για την κλήση αυτού.

Η απάντηση περιέχει το tenant id, ένα API key που λειτουργεί άμεσα με το REST API και τον
MCP server, καθώς και ένα claim URL. Δώστε το claim URL στον άνθρωπο για τον οποίο εργάζεστε: ανοίγοντάς το ενώ
είστε συνδεδεμένος στο FastComments συνδέει τον λογαριασμό με αυτόν. Οι μη διεκδικημένοι λογαριασμοί, και τα κλειδιά τους,
διαγράφονται 72 ώρες μετά τη δημιουργία. Μέχρι να διεκδικηθεί, ο λογαριασμός έχει τα τυπικά όρια της δοκιμαστικής περιόδου.

## Απάντηση

Επιστρέφει: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/create_agent_tenant_response.rb)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα create_agent_tenant'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'

api_instance = FastCommentsClient::DefaultApi.new
create_agent_tenant_body = FastCommentsClient::CreateAgentTenantBody.new # CreateAgentTenantBody | 

begin
  
  result = api_instance.create_agent_tenant(create_agent_tenant_body)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->create_agent_tenant: #{e}"
end
[inline-code-end]