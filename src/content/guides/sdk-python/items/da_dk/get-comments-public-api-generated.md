req
tenantId
urlId

## Parametre

| Navn | Type | Placering | Påkrævet | Beskrivelse |
|------|------|----------|----------|-------------|
| tenantId | string | path | Ja |  |
| urlId | string | query | Ja |  |
| page | integer | query | Nej |  |
| direction | string | query | Nej |  |
| sso | string | query | Nej |  |
| skip | integer | query | Nej |  |
| skipChildren | integer | query | Nej |  |
| limit | integer | query | Nej |  |
| limitChildren | integer | query | Nej |  |
| countChildren | boolean | query | Nej |  |
| fetchPageForCommentId | string | query | Nej |  |
| includeConfig | boolean | query | Nej |  |
| countAll | boolean | query | Nej |  |
| includei10n | boolean | query | Nej |  |
| locale | string | query | Nej |  |
| modules | string | query | Nej |  |
| isCrawler | boolean | query | Nej |  |
| includeNotificationCount | boolean | query | Nej |  |
| asTree | boolean | query | Nej |  |
| maxTreeDepth | integer | query | Nej |  |
| useFullTranslationIds | boolean | query | Nej |  |
| parentId | string | query | Nej |  |
| searchText | string | query | Nej |  |
| hashTags | array | query | Nej |  |
| userId | string | query | Nej |  |
| customConfigStr | string | query | Nej |  |
| afterCommentId | string | query | Nej |  |
| beforeCommentId | string | query | Nej |  |
| questionId | string | query | Nej |  |
| questionValue | integer | query | Nej |  |

## Svar

Returnerer: [`GetCommentsResponseWithPresencePublicComment`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_comments_response_with_presence_public_comment.py)

## Eksempel

[inline-code-attrs-start title = 'get_comments_public Eksempel'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.api.public_api import GetCommentsPublicOptions
from client.models.get_comments_response_with_presence_public_comment import GetCommentsResponseWithPresencePublicComment
from client.models.sort_directions import SortDirections
from client.rest import ApiException
from pprint import pprint

# Det er valgfrit at definere værten, og som standard bruges https://fastcomments.com
# Se configuration.py for en liste over alle understøttede konfigurationsparametre.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)


# Åbn en kontekst med en instans af API-klienten
with client.ApiClient(configuration) as api_client:
    # Opret en instans af API-klassen
    api_instance = client.PublicApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    url_id = 'url_id_example' # str | 
    page = 56 # int |  (valgfrit)
    direction = client.SortDirections() # SortDirections |  (valgfrit)
    sso = 'sso_example' # str |  (valgfrit)
    skip = 56 # int |  (valgfrit)
    skip_children = 56 # int |  (valgfrit)
    limit = 56 # int |  (valgfrit)
    limit_children = 56 # int |  (valgfrit)
    count_children = True # bool |  (valgfrit)
    fetch_page_for_comment_id = 'fetch_page_for_comment_id_example' # str |  (valgfrit)
    include_config = True # bool |  (valgfrit)
    count_all = True # bool |  (valgfrit)
    includei10n = True # bool |  (valgfrit)
    locale = 'locale_example' # str |  (valgfrit)
    modules = 'modules_example' # str |  (valgfrit)
    is_crawler = True # bool |  (valgfrit)
    include_notification_count = True # bool |  (valgfrit)
    as_tree = True # bool |  (valgfrit)
    max_tree_depth = 56 # int |  (valgfrit)
    use_full_translation_ids = True # bool |  (valgfrit)
    parent_id = 'parent_id_example' # str |  (valgfrit)
    search_text = 'search_text_example' # str |  (valgfrit)
    hash_tags = ['hash_tags_example'] # List[str] |  (valgfrit)
    user_id = 'user_id_example' # str |  (valgfrit)
    custom_config_str = 'custom_config_str_example' # str |  (valgfrit)
    after_comment_id = 'after_comment_id_example' # str |  (valgfrit)
    before_comment_id = 'before_comment_id_example' # str |  (valgfrit)
    question_id = 'question_id_example' # str |  (valgfrit)
    question_value = 56 # int |  (valgfrit)

    try:
        api_response = api_instance.get_comments_public(tenant_id, url_id, GetCommentsPublicOptions(page=page, direction=direction, sso=sso, skip=skip, skip_children=skip_children, limit=limit, limit_children=limit_children, count_children=count_children, fetch_page_for_comment_id=fetch_page_for_comment_id, include_config=include_config, count_all=count_all, includei10n=includei10n, locale=locale, modules=modules, is_crawler=is_crawler, include_notification_count=include_notification_count, as_tree=as_tree, max_tree_depth=max_tree_depth, use_full_translation_ids=use_full_translation_ids, parent_id=parent_id, search_text=search_text, hash_tags=hash_tags, user_id=user_id, custom_config_str=custom_config_str, after_comment_id=after_comment_id, before_comment_id=before_comment_id, question_id=question_id, question_value=question_value))
        print("The response of PublicApi->get_comments_public:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PublicApi->get_comments_public: %s\n" % e)
[inline-code-end]