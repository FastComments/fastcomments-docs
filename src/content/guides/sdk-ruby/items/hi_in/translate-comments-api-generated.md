दिए गए कमेंट्स को विजेट लोकेल में अनुवादित करता है। केवल तब उपलब्ध जब संबंधित विजेट कस्टमाइज़ेशन रूल में Comment Translation को Automatic या Manual पर सेट किया गया हो।

## पैरामीटर्स

| नाम | प्रकार | लोकेशन | आवश्यक | विवरण |
|------|------|----------|----------|-------------|
| tenantId | string | path | हाँ |  |
| urlId | string | query | हाँ |  |
| sso | string | query | नहीं |  |
| locale | string | query | नहीं |  |

## रिस्पॉन्स

रिटर्न करता है: [`CommentTranslationsResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/comment_translations_response.rb)

## उदाहरण

[inline-code-attrs-start title = 'translate_comments उदाहरण'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'

api_instance = FastCommentsClient::PublicApi.new
tenant_id = 'tenant_id_example' # String | 
url_id = 'url_id_example' # String | 
comment_translations_request = FastCommentsClient::CommentTranslationsRequest.new({comment_ids: ['comment_ids_example']}) # CommentTranslationsRequest | 
opts = {
  sso: 'sso_example', # String | 
  locale: 'locale_example' # String | 
}

begin
  
  result = api_instance.translate_comments(tenant_id, url_id, comment_translations_request, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling PublicApi->translate_comments: #{e}"
end
[inline-code-end]