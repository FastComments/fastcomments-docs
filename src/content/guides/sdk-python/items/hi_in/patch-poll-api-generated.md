पोल को उसकी गिनती बनाए रखते हुए उसी स्थान पर संपादित करें: प्रश्न बदलें, किसी विकल्प का लेबल बदलें, उसे बंद या फिर से खोलें,
या बदलें कि वोटर्स को कौन देख सकता है। विकल्पों को id द्वारा संबोधित किया जाता है - उन्हें जोड़ने, हटाने या पुनर्व्यवस्थित करने के लिए, पूरी सूची PUT करें।

## पैरामीटर

| नाम | प्रकार | स्थान | आवश्यक | विवरण |
|------|------|----------|----------|-------------|
| tenantId | string | query | हाँ |  |
| commentId | string | path | हाँ |  |

## प्रतिक्रिया

रिटर्न करता है: [`SavePollResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/save_poll_response.py)

## उदाहरण

[inline-code-attrs-start title = 'patch_poll उदाहरण'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.models.comment_poll_patch import CommentPollPatch
from client.models.save_poll_response import SavePollResponse
from client.rest import ApiException
from pprint import pprint

# होस्ट को परिभाषित करना वैकल्पिक है और इसका डिफ़ॉल्ट https://fastcomments.com है
# सभी समर्थित कॉन्फ़िगरेशन पैरामीटर की सूची के लिए configuration.py देखें।
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# क्लाइंट को API सर्वर सुरक्षा नीति के अनुसार
# प्रमाणीकरण और अधिकृत करने के पैरामीटर कॉन्फ़िगर करने होंगे।
# प्रत्येक प्रमाणीकरण विधि के उदाहरण नीचे दिए गए हैं, अपने
# प्रमाणीकरण उपयोग केस को पूरा करने वाले उदाहरण का उपयोग करें।

# API कुंजी प्राधिकरण कॉन्फ़िगर करें: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# यदि आवश्यक हो तो API कुंजी के लिए उपसर्ग (जैसे Bearer) सेटअप करने के लिए नीचे दिया कोड अनकमेंट करें
# configuration.api_key_prefix['api_key'] = 'Bearer'

# API क्लाइंट के एक इंस्टेंस के साथ एक कॉन्टेक्स्ट दर्ज करें
with client.ApiClient(configuration) as api_client:
    # API क्लास का एक इंस्टेंस बनाएं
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