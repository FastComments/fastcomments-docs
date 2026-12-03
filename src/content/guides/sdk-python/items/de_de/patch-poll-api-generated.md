Bearbeiten Sie eine Umfrage direkt an Ort und Stelle und behalten Sie dabei ihre Stimmenzählungen bei: Ändern Sie die Frage, benennen Sie eine Option um, schließen Sie die Umfrage oder öffnen Sie sie wieder,
oder ändern Sie, wer die Wähler sehen darf. Optionen werden über die id adressiert - um sie hinzuzufügen, zu entfernen oder neu zu ordnen, übergeben Sie die vollständige Liste per PUT.

## Parameter

| Name | Typ | Ort | Erforderlich | Beschreibung |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja |  |
| commentId | string | path | Ja |  |

## Antwort

Gibt zurück: [`SavePollResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/save_poll_response.py)

## Beispiel

[inline-code-attrs-start title = 'patch_poll Beispiel'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.models.comment_poll_patch import CommentPollPatch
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
    comment_poll_patch = client.CommentPollPatch() # CommentPollPatch | 

    try:
        api_response = api_instance.patch_poll(tenant_id, comment_id, comment_poll_patch)
        print("The response of DefaultApi->patch_poll:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->patch_poll: %s\n" % e)
[inline-code-end]