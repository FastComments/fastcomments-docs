## Παράμετροι

| Όνομα | Τύπος | Τοποθεσία | Απαιτείται | Περιγραφή |
|------|------|----------|----------|-------------|
| tenantId | string | path | Ναι |  |
| urlId | string | query | Ναι |  |
| sso | string | query | Όχι |  |
| includeUserInfo | string | query | Όχι | Όταν οριστεί, επιστρέφει τους χρήστες για κάθε react id (avatars και ονόματα χρηστών). Γίνεται αποδεκτή μόνο η τιμή "public", η οποία παραλείπει τα ιδιωτικά προφίλ. |

## Απάντηση

Επιστρέφει: [`GetV2PageReacts`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_v2_page_reacts.py)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα get_v2_page_reacts'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.api.public_api import GetV2PageReactsOptions
from client.models.get_v2_page_reacts import GetV2PageReacts
from client.models.page_react_include_user_info import PageReactIncludeUserInfo
from client.rest import ApiException
from pprint import pprint

# Ο ορισμός του host είναι προαιρετικός και η προεπιλογή είναι https://fastcomments.com
# Δείτε το configuration.py για μια λίστα με όλες τις υποστηριζόμενες παραμέτρους ρυθμίσεων.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)


# Εισάγετε ένα context με ένα instance του API client
with client.ApiClient(configuration) as api_client:
    # Δημιουργήστε ένα instance της κλάσης API
    api_instance = client.PublicApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    url_id = 'url_id_example' # str | 
    sso = 'sso_example' # str |  (προαιρετικό)
    include_user_info = client.PageReactIncludeUserInfo() # PageReactIncludeUserInfo | Όταν οριστεί, επιστρέφει τους χρήστες για κάθε react id (avatars και ονόματα χρηστών). Γίνεται αποδεκτή μόνο η τιμή \"public\", η οποία παραλείπει τα ιδιωτικά προφίλ. (προαιρετικό)

    try:
        api_response = api_instance.get_v2_page_reacts(tenant_id, url_id, GetV2PageReactsOptions(sso=sso, include_user_info=include_user_info))
        print("The response of PublicApi->get_v2_page_reacts:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PublicApi->get_v2_page_reacts: %s\n" % e)
[inline-code-end]