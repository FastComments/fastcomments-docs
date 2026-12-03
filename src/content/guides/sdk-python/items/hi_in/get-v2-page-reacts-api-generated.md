## पैरामीटर

| नाम | प्रकार | स्थान | आवश्यक | विवरण |
|------|------|----------|----------|-------------|
| tenantId | string | path | हाँ |  |
| urlId | string | query | हाँ |  |
| sso | string | query | नहीं |  |
| includeUserInfo | string | query | नहीं | सेट करने पर, प्रत्येक react id के लिए उपयोगकर्ताओं (अवतार और यूज़रनेम) को लौटाता है। केवल "public" स्वीकार किया जाता है, जो निजी प्रोफाइलों को छोड़ देता है। |

## प्रतिक्रिया

लौटाता है: [`GetV2PageReacts`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_v2_page_reacts.py)

## उदाहरण

[inline-code-attrs-start title = 'get_v2_page_reacts उदाहरण'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.api.public_api import GetV2PageReactsOptions
from client.models.get_v2_page_reacts import GetV2PageReacts
from client.models.page_react_include_user_info import PageReactIncludeUserInfo
from client.rest import ApiException
from pprint import pprint

# होस्ट परिभाषित करना वैकल्पिक है और डिफ़ॉल्ट रूप से https://fastcomments.com होता है
# सभी समर्थित कॉन्फ़िगरेशन पैरामीटर की सूची के लिए configuration.py देखें।
configuration = client.Configuration(
    host = "https://fastcomments.com"
)


# API क्लाइंट के इंस्टेंस के साथ एक कॉन्टेक्स्ट दर्ज करें
with client.ApiClient(configuration) as api_client:
    # API क्लास का एक इंस्टेंस बनाएं
    api_instance = client.PublicApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    url_id = 'url_id_example' # str | 
    sso = 'sso_example' # str |  (वैकल्पिक)
    include_user_info = client.PageReactIncludeUserInfo() # PageReactIncludeUserInfo | सेट करने पर, प्रत्येक react id के लिए उपयोगकर्ताओं (अवतार और यूज़रनेम) को लौटाता है। केवल \"public\" स्वीकार किया जाता है, जो निजी प्रोफाइलों को छोड़ देता है। (वैकल्पिक)

    try:
        api_response = api_instance.get_v2_page_reacts(tenant_id, url_id, GetV2PageReactsOptions(sso=sso, include_user_info=include_user_info))
        print("The response of PublicApi->get_v2_page_reacts:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PublicApi->get_v2_page_reacts: %s\n" % e)
[inline-code-end]