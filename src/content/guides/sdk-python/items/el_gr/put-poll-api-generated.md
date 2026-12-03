Επισυνάπτει μια δημοσκόπηση σε ένα σχόλιο, ή ορίζει την πλήρη κατάσταση της δημοσκόπησης που έχει ήδη.

Οι επιλογές αντιστοιχίζονται με βάση το id: μια επιλογή που αποστέλλεται με το id μιας υπάρχουσας επιλογής διατηρεί τις ψήφους της (και λαμβάνει τη
νέα ετικέτα και θέση), μια επιλογή που αποστέλλεται χωρίς id προστίθεται, και οι υπάρχουσες επιλογές που παραλείπονται από τη λίστα
αφαιρούνται μαζί με τις ψήφους που έχουν κατατεθεί σε αυτές.

Η διατήρηση καμία υπάρχοντα id επιλογών σε μια δημοσκόπηση που έχει ψήφους διαγράφει όλες αυτές, οπότε αυτό απαιτεί replaceVotes=true.

## Παράμετροι

| Όνομα | Τύπος | Τοποθεσία | Απαιτείται | Περιγραφή |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ναι |  |
| commentId | string | path | Ναι |  |
| replaceVotes | boolean | query | Όχι |  |

## Απάντηση

Επιστρέφει: [`SavePollResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/save_poll_response.py)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα put_poll'; type = 'python'; isFunctional = false; inline-code-attrs-end]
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