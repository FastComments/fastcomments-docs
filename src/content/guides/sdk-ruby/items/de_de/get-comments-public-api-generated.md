req
tenantId
urlId

## Parameter

| Name | Typ | Ort | Erforderlich | Beschreibung |
|------|------|----------|----------|-------------|
| tenantId | string | path | Ja |  |
| urlId | string | query | Ja |  |
| page | integer | query | Nein |  |
| direction | string | query | Nein |  |
| sso | string | query | Nein |  |
| skip | integer | query | Nein |  |
| skipChildren | integer | query | Nein |  |
| limit | integer | query | Nein |  |
| limitChildren | integer | query | Nein |  |
| countChildren | boolean | query | Nein |  |
| fetchPageForCommentId | string | query | Nein |  |
| includeConfig | boolean | query | Nein |  |
| countAll | boolean | query | Nein |  |
| includei10n | boolean | query | Nein |  |
| locale | string | query | Nein |  |
| modules | string | query | Nein |  |
| isCrawler | boolean | query | Nein |  |
| includeNotificationCount | boolean | query | Nein |  |
| asTree | boolean | query | Nein |  |
| maxTreeDepth | integer | query | Nein |  |
| useFullTranslationIds | boolean | query | Nein |  |
| parentId | string | query | Nein |  |
| searchText | string | query | Nein |  |
| hashTags | array | query | Nein |  |
| userId | string | query | Nein |  |
| customConfigStr | string | query | Nein |  |
| afterCommentId | string | query | Nein |  |
| beforeCommentId | string | query | Nein |  |
| questionId | string | query | Nein |  |
| questionValue | integer | query | Nein |  |

## Antwort

Gibt zurück: [`GetCommentsResponseWithPresencePublicComment`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_comments_response_with_presence_public_comment.rb)

## Beispiel

[inline-code-attrs-start title = 'get_comments_public Beispiel'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'

api_instance = FastCommentsClient::PublicApi.new
tenant_id = 'tenant_id_example' # String | 
url_id = 'url_id_example' # String | 
opts = {
  page: 56, # Integer | 
  direction: FastCommentsClient::SortDirections::OF, # SortDirections | 
  sso: 'sso_example', # String | 
  skip: 56, # Integer | 
  skip_children: 56, # Integer | 
  limit: 56, # Integer | 
  limit_children: 56, # Integer | 
  count_children: true, # Boolean | 
  fetch_page_for_comment_id: 'fetch_page_for_comment_id_example', # String | 
  include_config: true, # Boolean | 
  count_all: true, # Boolean | 
  includei10n: true, # Boolean | 
  locale: 'locale_example', # String | 
  modules: 'modules_example', # String | 
  is_crawler: true, # Boolean | 
  include_notification_count: true, # Boolean | 
  as_tree: true, # Boolean | 
  max_tree_depth: 56, # Integer | 
  use_full_translation_ids: true, # Boolean | 
  parent_id: 'parent_id_example', # String | 
  search_text: 'search_text_example', # String | 
  hash_tags: ['inner_example'], # Array<String> | 
  user_id: 'user_id_example', # String | 
  custom_config_str: 'custom_config_str_example', # String | 
  after_comment_id: 'after_comment_id_example', # String | 
  before_comment_id: 'before_comment_id_example', # String | 
  question_id: 'question_id_example', # String | 
  question_value: 56 # Integer | 
}

begin
  
  result = api_instance.get_comments_public(tenant_id, url_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling PublicApi->get_comments_public: #{e}"
end
[inline-code-end]