req
tenantId
urlId

## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| tenant_id | String | Ja |  |
| url_id | String | Ja |  |
| page | i32 | Nee |  |
| direction | models::SortDirections | Nee |  |
| sso | String | Nee |  |
| skip | i32 | Nee |  |
| skip_children | i32 | Nee |  |
| limit | i32 | Nee |  |
| limit_children | i32 | Nee |  |
| count_children | bool | Nee |  |
| fetch_page_for_comment_id | String | Nee |  |
| include_config | bool | Nee |  |
| count_all | bool | Nee |  |
| includei10n | bool | Nee |  |
| locale | String | Nee |  |
| modules | String | Nee |  |
| is_crawler | bool | Nee |  |
| include_notification_count | bool | Nee |  |
| as_tree | bool | Nee |  |
| max_tree_depth | i32 | Nee |  |
| use_full_translation_ids | bool | Nee |  |
| parent_id | String | Nee |  |
| search_text | String | Nee |  |
| hash_tags | Vec<String> | Nee |  |
| user_id | String | Nee |  |
| custom_config_str | String | Nee |  |
| after_comment_id | String | Nee |  |
| before_comment_id | String | Nee |  |
| question_id | String | Nee |  |
| question_value | i32 | Nee |  |

## Response

Geeft terug: `GetCommentsResponseWithPresencePublicComment`

## Example

[inline-code-attrs-start title = 'get_comments_public Voorbeeld'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
async fn fetch_comments() -> Result<(), Error> {
    let params = GetCommentsPublicParams {
        tenant_id: "acme-corp-tenant".to_string(),
        url_id: "news/article".to_string(),
        page: Some(1),
        direction: Some(models::SortDirections::Desc),
        limit: Some(25),
        limit_children: Some(5),
        count_children: Some(true),
        count_all: Some(true),
        as_tree: Some(true),
        max_tree_depth: Some(3),
        include_notification_count: Some(true),
        locale: Some("en-US".to_string()),
        sso: None,
        skip: None,
        skip_children: None,
        fetch_page_for_comment_id: None,
        include_config: None,
        includei10n: None,
        is_crawler: None,
        use_full_translation_ids: None,
        parent_id: None,
        search_text: None,
        hash_tags: None,
        user_id: None,
        custom_config_str: None,
        after_comment_id: None,
        before_comment_id: None,
        question_id: None,
        question_value: None,
    };

    let comments = get_comments_public(&configuration, params).await?;
    println!("Fetched {} comments", comments.comments.len());
    Ok(())
}
[inline-code-end]