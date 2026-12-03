पोल पर वोट दर्ज करें, या किसी मौजूदा वोट को दूसरे विकल्प पर स्थानांतरित करें। एक मतदाता का प्रति पोल अधिकतम एक वोट होता है, इसलिए उसी मतदाता के लिए इसे दोबारा कॉल करने पर नया वोट जोड़ने के बजाय उनका वोट स्थानांतरित हो जाता है।

यह साइट की पोल सेटिंग्स का पालन करता है: यदि वोटिंग केवल लॉग-इन उपयोगकर्ताओं के लिए सेट है, तो केवल anonUserId के साथ वोट अस्वीकार कर दिया जाता है, और गुमनाम वोट प्रति IP प्रति पोल रेट-लिमिटेड होते हैं।

## पैरामीटर

| नाम | प्रकार | स्थान | आवश्यक | विवरण |
|------|------|----------|----------|-------------|
| tenantId | string | query | हाँ |  |

## प्रतिक्रिया

रिटर्न: [`CreatePollVoteResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/create_poll_vote_response.rb)

## उदाहरण

[inline-code-attrs-start title = 'create_poll_vote उदाहरण'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# प्रमाणीकरण सेटअप करें
FastCommentsClient.configure do |config|
  # API कुंजी प्रमाणीकरण कॉन्फ़िगर करें: api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # API कुंजी के लिए उपसर्ग सेट करने के लिए निम्नलिखित पंक्ति को अनकमेंट करें, जैसे 'Bearer' (डिफ़ॉल्ट nil है)
  # config.api_key_prefix['x-api-key'] = 'Bearer'
end

api_instance = FastCommentsClient::DefaultApi.new
tenant_id = 'tenant_id_example' # String | 
create_poll_vote_body = FastCommentsClient::CreatePollVoteBody.new({comment_id: 'comment_id_example', option_id: 'option_id_example'}) # CreatePollVoteBody | 

begin
  
  result = api_instance.create_poll_vote(tenant_id, create_poll_vote_body)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->create_poll_vote: #{e}"
end
[inline-code-end]