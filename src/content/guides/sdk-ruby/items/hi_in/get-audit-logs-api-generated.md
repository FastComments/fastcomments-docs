## पैरामीटर

| नाम | प्रकार | स्थान | आवश्यक | विवरण |
|------|------|----------|----------|-------------|
| tenantId | string | query | हाँ | वह टेनेंट जिसके लिए ऑडिट लॉग पढ़ने हैं। |
| limit | integer | query | नहीं | कितने लॉग लौटाने हैं। अधिकतम 10000, डिफ़ॉल्ट 1000। |
| skip | integer | query | नहीं | पेजिंग के लिए कितने लॉग छोड़ने हैं। |
| order | string | query | नहीं | इवेंट समय पर सॉर्ट दिशा। डिफ़ॉल्ट DESC (नवीनतम पहले)। |
| after | integer | query | नहीं |  |
| before | integer | query | नहीं |  |
| username | string | query | नहीं | केवल इस यूज़रनेम द्वारा किए गए इवेंट लौटाएँ। |
| ip | string | query | नहीं | केवल इस IP पते से इवेंट लौटाएँ। |
| crudType | string | query | नहीं | केवल इस प्रकार के इवेंट लौटाएँ: c, r, u, d, या login। |
| resourceName | string | query | नहीं | केवल इस रिसोर्स के लिए इवेंट लौटाएँ, जैसे User या Moderator। |
| targetId | string | query | नहीं | केवल वे इवेंट लौटाएँ जिनकी प्रभावित वस्तु की यह id है। |
| target | string | query | नहीं | प्रभावित वस्तु के लेबल पर केस-असंवेदनशील सबस्ट्रिंग मैच, जैसे यूज़रनेम या ईमेल। |
| includeManagedTenants | boolean | query | नहीं | उन टेनेंट्स के इवेंट भी लौटाएँ जिन्हें यह टेनेंट प्रबंधित करता है। |

## प्रतिक्रिया

लौटाता है: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_audit_logs_response.rb)

## उदाहरण

[inline-code-attrs-start title = 'get_audit_logs उदाहरण'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# प्रमाणीकरण सेटअप
FastCommentsClient.configure do |config|
  # API की प्रमाणीकरण कॉन्फ़िगर करें: api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # API की के लिए प्रीफ़िक्स सेट करने के लिए निम्नलिखित पंक्ति को अनकमेंट करें, जैसे 'Bearer' (डिफ़ॉल्ट nil)
  # config.api_key_prefix['x-api-key'] = 'Bearer'
end

api_instance = FastCommentsClient::DefaultApi.new
tenant_id = 'tenant_id_example' # String | वह टेनेंट जिसके लिए ऑडिट लॉग पढ़ने हैं।
opts = {
  limit: 56, # Integer | कितने लॉग लौटाने हैं। अधिकतम 10000, डिफ़ॉल्ट 1000।
  skip: 56, # Integer | पेजिंग के लिए कितने लॉग छोड़ने हैं।
  order: FastCommentsClient::SORTDIR::ASC, # SORTDIR | इवेंट समय पर सॉर्ट दिशा। डिफ़ॉल्ट DESC (नवीनतम पहले)।
  after: 789, # Integer | 
  before: 789, # Integer | 
  username: 'username_example', # String | केवल इस यूज़रनेम द्वारा किए गए इवेंट लौटाएँ।
  ip: 'ip_example', # String | केवल इस IP पते से इवेंट लौटाएँ।
  crud_type: 'crud_type_example', # String | केवल इस प्रकार के इवेंट लौटाएँ: c, r, u, d, या login।
  resource_name: 'resource_name_example', # String | केवल इस रिसोर्स के लिए इवेंट लौटाएँ, जैसे User या Moderator।
  target_id: 'target_id_example', # String | केवल वे इवेंट लौटाएँ जिनकी प्रभावित वस्तु की यह id है।
  target: 'target_example', # String | प्रभावित वस्तु के लेबल पर केस-असंवेदनशील सबस्ट्रिंग मैच, जैसे यूज़रनेम या ईमेल।
  include_managed_tenants: true # Boolean | उन टेनेंट्स के इवेंट भी लौटाएँ जिन्हें यह टेनेंट प्रबंधित करता है।
}

begin
  
  result = api_instance.get_audit_logs(tenant_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->get_audit_logs: #{e}"
end
[inline-code-end]