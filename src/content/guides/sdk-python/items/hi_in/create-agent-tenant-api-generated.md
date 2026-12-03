बिना मानवीय साइनअप के AI एजेंट के लिए एक नया ट्रायल खाता बनाता है। इसे कॉल करने के लिए किसी API कुंजी की आवश्यकता नहीं है।

प्रतिक्रिया में tenant id, एक API कुंजी शामिल है जो तुरंत REST API और MCP सर्वर के विरुद्ध काम करती है, और एक claim URL। Claim URL उस व्यक्ति को दें जिसके लिए आप काम कर रहे हैं: FastComments में लॉग इन होने के दौरान इसे खोलने पर खाता उनसे जुड़ जाता है। बिना claimed खाते, और उनकी कुंजियाँ, बनाए जाने के 72 घंटे बाद हटा दी जाती हैं। Claim होने तक, खाते पर मानक ट्रायल सीमाएँ लागू होती हैं।

## प्रतिक्रिया

Returns: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/create_agent_tenant_response.py)

## उदाहरण

[inline-code-attrs-start title = 'create_agent_tenant उदाहरण'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.models.create_agent_tenant_body import CreateAgentTenantBody
from client.models.create_agent_tenant_response import CreateAgentTenantResponse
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
    api_instance = client.DefaultApi(api_client)
    create_agent_tenant_body = client.CreateAgentTenantBody() # CreateAgentTenantBody | 

    try:
        api_response = api_instance.create_agent_tenant(create_agent_tenant_body)
        print("The response of DefaultApi->create_agent_tenant:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->create_agent_tenant: %s\n" % e)
[inline-code-end]