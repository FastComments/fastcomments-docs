टेनेंट के बैच जॉब (इंपोर्ट, एक्सपोर्ट, पेज माइग्रेशन...), नवीनतम पहले।

## पैरामीटर

| नाम | प्रकार | स्थान | आवश्यक | विवरण |
|------|------|----------|----------|-------------|
| tenantId | string | query | हाँ |  |
| type | string | query | नहीं | केवल इस प्रकार के जॉब, उदाहरण के लिए migrate-pages। |
| status | string | query | नहीं | केवल इस स्थिति में जॉब: requested, running, success या failed। |
| skip | integer | query | नहीं | पेजिंग के लिए कितने जॉब छोड़ने हैं। |

## प्रतिक्रिया

रिटर्न करता है: [`GetBatchJobsAPIResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_batch_jobs_api_response.rb)

## उदाहरण

[inline-code-attrs-start title = 'get_batch_jobs उदाहरण'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# प्राधिकरण सेटअप करें
FastCommentsClient.configure do |config|
  # API कुंजी प्राधिकरण कॉन्फ़िगर करें: api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # API कुंजी के लिए उपसर्ग सेट करने के लिए निम्नलिखित पंक्ति को अनकमेंट करें, जैसे 'Bearer' (डिफ़ॉल्ट nil है)
  # config.api_key_prefix['x-api-key'] = 'Bearer'
end

api_instance = FastCommentsClient::DefaultApi.new
tenant_id = 'tenant_id_example' # String | 
opts = {
  type: 'type_example', # String | केवल इस प्रकार के जॉब, उदाहरण के लिए migrate-pages।
  status: 'status_example', # String | केवल इस स्थिति में जॉब: requested, running, success या failed।
  skip: 56 # Integer | पेजिंग के लिए कितने जॉब छोड़ने हैं।
}

begin
  
  result = api_instance.get_batch_jobs(tenant_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->get_batch_jobs: #{e}"
end
[inline-code-end]