किसी पेज के लिए कस्टम रिएक्ट काउंट्स, वैकल्पिक रूप से रिएक्ट करने वाले उपयोगकर्ताओं के साथ।

## पैरामीटर

| नाम | प्रकार | स्थान | आवश्यक | विवरण |
|------|------|----------|----------|-------------|
| tenantId | string | query | हाँ |  |
| urlId | string | query | हाँ |  |
| includeUserInfo | string | query | नहीं | "public" निजी प्रोफ़ाइल वाले उपयोगकर्ताओं को छोड़ देता है, "include-private" उन्हें शामिल करता है। |

## प्रतिक्रिया

रिटर्न करता है: [`GetPageReactsAPIResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_page_reacts_api_response.py)

## उदाहरण

[inline-code-attrs-start title = 'get_page_reacts उदाहरण'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.models.get_page_reacts_api_response import GetPageReactsAPIResponse
from client.models.page_react_include_user_info import PageReactIncludeUserInfo
from client.rest import ApiException
from pprint import pprint

# होस्ट परिभाषित करना वैकल्पिक है और यह डिफ़ॉल्ट रूप से https://fastcomments.com होता है
# सभी समर्थित कॉन्फ़िगरेशन पैरामीटर की सूची के लिए configuration.py देखें।
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# क्लाइंट को API सर्वर सुरक्षा नीति के अनुसार
# प्रमाणीकरण और अधिकृति पैरामीटर कॉन्फ़िगर करने होंगे।
# प्रत्येक ऑथ मेथड के उदाहरण नीचे दिए गए हैं, अपने ऑथ उपयोग के
# अनुरूप उदाहरण का उपयोग करें।

# API key authorization: api_key कॉन्फ़िगर करें
configuration.api_key['api_key'] = os.environ["API_KEY"]

# यदि आवश्यक हो तो API key के लिए प्रीफ़िक्स (जैसे Bearer) सेटअप करने के लिए नीचे को अनकमेंट करें
# configuration.api_key_prefix['api_key'] = 'Bearer'

# API क्लाइंट के इंस्टेंस के साथ एक कॉन्टेक्स्ट दर्ज करें
with client.ApiClient(configuration) as api_client:
    # API क्लास का एक इंस्टेंस बनाएं
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    url_id = 'url_id_example' # str | 
    include_user_info = client.PageReactIncludeUserInfo() # PageReactIncludeUserInfo | \"public\" निजी प्रोफ़ाइल वाले उपयोगकर्ताओं को छोड़ देता है, \"include-private\" उन्हें शामिल करता है। (वैकल्पिक)

    try:
        api_response = api_instance.get_page_reacts(tenant_id, url_id, include_user_info=include_user_info)
        print("The response of DefaultApi->get_page_reacts:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->get_page_reacts: %s\n" % e)
[inline-code-end]