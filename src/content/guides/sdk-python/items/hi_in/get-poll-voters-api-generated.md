किस विकल्प के लिए किसने वोट दिया। गुमनाम पोल कभी उत्तर नहीं देते, केवल-एडमिन पोल केवल एडमिन या मॉडरेटर के लिए उत्तर देते हैं।

## पैरामीटर

| नाम | प्रकार | स्थान | आवश्यक | विवरण |
|------|------|----------|----------|-------------|
| tenantId | string | path | हाँ |  |
| commentId | string | path | हाँ |  |
| urlId | string | query | नहीं |  |
| page | integer | query | नहीं |  |
| search | string | query | नहीं |  |
| sso | string | query | नहीं |  |

## प्रतिक्रिया

रिटर्न: [`GetPollVoterNamesSuccessResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_poll_voter_names_success_response.py)

## उदाहरण

[inline-code-attrs-start title = 'get_poll_voters उदाहरण'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.api.public_api import GetPollVotersOptions
from client.models.get_poll_voter_names_success_response import GetPollVoterNamesSuccessResponse
from client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://fastcomments.com
# See configuration.py for a list of all supported configuration parameters.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)


# Enter a context with an instance of the API client
with client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = client.PublicApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    comment_id = 'comment_id_example' # str | 
    url_id = 'url_id_example' # str |  (optional)
    page = 56 # int |  (optional)
    search = 'search_example' # str |  (optional)
    sso = 'sso_example' # str |  (optional)

    try:
        api_response = api_instance.get_poll_voters(tenant_id, comment_id, GetPollVotersOptions(url_id=url_id, page=page, search=search, sso=sso))
        print("The response of PublicApi->get_poll_voters:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PublicApi->get_poll_voters: %s\n" % e)
[inline-code-end]