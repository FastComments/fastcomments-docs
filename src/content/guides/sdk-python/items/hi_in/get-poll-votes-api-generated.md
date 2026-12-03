एक पोल की गिनती के पीछे के व्यक्तिगत वोट, सबसे पुराने पहले।

एक पोल एक कमेंट से संबंधित होता है, इसलिए वोट हमेशा एक बार में एक पोल के लिए पढ़े जाते हैं - commentId आवश्यक है। इससे हर क्वेरी उस कलेक्शन के पहले से मौजूद इंडेक्स पर ही चलती है।

यह पोल की प्राइवेसी का पालन करता है: एक अनाम (anonymous) पोल के वोट नहीं पढ़े जा सकते (poll-anonymous), यहाँ या id द्वारा।

## पैरामीटर

| नाम | प्रकार | स्थान | आवश्यक | विवरण |
|------|------|----------|----------|-------------|
| tenantId | string | query | हाँ |  |
| commentId | string | query | हाँ |  |
| voterId | string | query | नहीं |  |
| optionId | string | query | नहीं |  |
| skip | integer | query | नहीं |  |

## प्रतिक्रिया

रिटर्न करता है: [`GetPollVotesResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_poll_votes_response.py)

## उदाहरण

[inline-code-attrs-start title = 'get_poll_votes उदाहरण'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.api.default_api import GetPollVotesOptions
from client.models.get_poll_votes_response import GetPollVotesResponse
from client.rest import ApiException
from pprint import pprint

# होस्ट परिभाषित करना वैकल्पिक है और यह डिफ़ॉल्ट रूप से https://fastcomments.com होता है
# सभी समर्थित कॉन्फ़िगरेशन पैरामीटर की सूची के लिए configuration.py देखें।
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# क्लाइंट को API सर्वर सुरक्षा नीति के अनुसार
# प्रमाणीकरण और ऑथराइज़ेशन पैरामीटर कॉन्फ़िगर करने होंगे।
# प्रत्येक ऑथ मेथड के उदाहरण नीचे दिए गए हैं, अपने ऑथ यूज़ केस के
# अनुरूप उदाहरण का उपयोग करें।

# API key ऑथराइज़ेशन कॉन्फ़िगर करें: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# यदि आवश्यक हो तो API key के लिए प्रीफ़िक्स (जैसे Bearer) सेटअप करने के लिए नीचे अनकमेंट करें
# configuration.api_key_prefix['api_key'] = 'Bearer'

# API क्लाइंट के इंस्टेंस के साथ एक कॉन्टेक्स्ट दर्ज करें
with client.ApiClient(configuration) as api_client:
    # API क्लास का एक इंस्टेंस बनाएँ
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    comment_id = 'comment_id_example' # str | 
    voter_id = 'voter_id_example' # str |  (वैकल्पिक)
    option_id = 'option_id_example' # str |  (वैकल्पिक)
    skip = 56 # int |  (वैकल्पिक)

    try:
        api_response = api_instance.get_poll_votes(tenant_id, comment_id, GetPollVotesOptions(voter_id=voter_id, option_id=option_id, skip=skip))
        print("The response of DefaultApi->get_poll_votes:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->get_poll_votes: %s\n" % e)
[inline-code-end]