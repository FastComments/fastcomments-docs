एक urlId या डोमेन से दूसरे में कमेंट्स, पेज और संबंधित रिकॉर्ड्स को स्थानांतरित करने वाली बैच जॉब कतार में जोड़ता है।
"urlId" माइग्रेशन केवल सटीक urlId से मेल खाते हैं। "domain" माइग्रेशन हर urlId और url के अंदर मान को खोजने/बदलने का काम करते हैं।
GET /api/v1/batch-jobs/{batchJobId} को पोल करें: जैसे ही यह पूरा होता है, इसमें प्रति-माइग्रेशन परिणाम और एक undoId होता है।

## पैरामीटर

| नाम | प्रकार | स्थान | आवश्यक | विवरण |
|------|------|----------|----------|-------------|
| tenantId | string | query | हाँ |  |

## प्रतिक्रिया

रिटर्न करता है: [`QueuePageMigrationJobAPIResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/queue_page_migration_job_api_response.rb)

## उदाहरण

[inline-code-attrs-start title = 'migrate_pages उदाहरण'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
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
migrate_api_pages_data = FastCommentsClient::MigrateAPIPagesData.new({migrations: [FastCommentsClient::PageMigration.new({from: 'from_example', to: 'to_example', type: FastCommentsClient::PageMigrationType::URL_ID})]}) # MigrateAPIPagesData | 

begin
  
  result = api_instance.migrate_pages(tenant_id, migrate_api_pages_data)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->migrate_pages: #{e}"
end
[inline-code-end]