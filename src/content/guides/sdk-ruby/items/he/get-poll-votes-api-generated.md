הקולות הבודדים מאחורי ספירות הסקר, מהישן לחדש.

סקר שייך לתגובה, ולכן קולות נקראים תמיד סקר אחד בכל פעם - commentId נדרש. זה
מבטיח שכל שאילתה תשתמש באינדקסים שכבר קיימים באוסף.

מכבד את פרטיות הסקר: את קולותיו של סקר אנונימי לא ניתן לקרוא (poll-anonymous), כאן או לפי מזהה.

## פרמטרים

| Name | Type | Location | Required | Description |
|------|------|----------|----------|-------------|
| tenantId | string | query | Yes |  |
| commentId | string | query | Yes |  |
| voterId | string | query | No |  |
| optionId | string | query | No |  |
| skip | integer | query | No |  |

## תגובה

מחזיר: [`GetPollVotesResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_poll_votes_response.rb)

## דוגמה

[inline-code-attrs-start title = 'דוגמת get_poll_votes'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# setup authorization
FastCommentsClient.configure do |config|
  # Configure API key authorization: api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # Uncomment the following line to set a prefix for the API key, e.g. 'Bearer' (defaults to nil)
  # config.api_key_prefix['x-api-key'] = 'Bearer'
end

api_instance = FastCommentsClient::DefaultApi.new
tenant_id = 'tenant_id_example' # String | 
comment_id = 'comment_id_example' # String | 
opts = {
  voter_id: 'voter_id_example', # String | 
  option_id: 'option_id_example', # String | 
  skip: 56 # Integer | 
}

begin
  
  result = api_instance.get_poll_votes(tenant_id, comment_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->get_poll_votes: #{e}"
end
[inline-code-end]