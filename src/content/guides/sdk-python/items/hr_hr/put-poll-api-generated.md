Priložite anketu komentaru ili postavite cijelo stanje ankete koju već ima.

Opcije se podudaraju po id: opcija poslana s id postojeće opcije zadržava svoje glasove (i preuzima novu
oznaku i poziciju), opcija poslana bez id dodaje se, a postojeće opcije izostavljene s popisa uklanjaju se
zajedno s glasovima danima na njima.

Ako na anketi koja ima glasove ne zadržite nijedan id postojeće opcije, svi se brišu, pa je za to potrebno replaceVotes=true.

## Parametri

| Naziv | Vrsta | Lokacija | Obavezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Da |  |
| commentId | string | path | Da |  |
| replaceVotes | boolean | query | Ne |  |

## Odgovor

Vraća: [`SavePollResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/save_poll_response.py)

## Primjer

[inline-code-attrs-start title = 'put_poll Primjer'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.models.comment_poll_put_input import CommentPollPutInput
from client.models.save_poll_response import SavePollResponse
from client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://fastcomments.com
# See configuration.py for a list of all supported configuration parameters.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_key'] = 'Bearer'

# Enter a context with an instance of the API client
with client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    comment_id = 'comment_id_example' # str | 
    comment_poll_put_input = client.CommentPollPutInput() # CommentPollPutInput | 
    replace_votes = True # bool |  (optional)

    try:
        api_response = api_instance.put_poll(tenant_id, comment_id, comment_poll_put_input, replace_votes=replace_votes)
        print("The response of DefaultApi->put_poll:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->put_poll: %s\n" % e)
[inline-code-end]