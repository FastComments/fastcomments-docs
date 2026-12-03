req
tenantId
urlId

## Parameter

| Name | Typ | Erforderlich | Beschreibung |
|------|------|----------|-------------|
| tenant_id | String | Ja |  |
| url_id | String | Ja |  |
| page | i32 | Nein |  |
| direction | models::SortDirections | Nein |  |
| sso | String | Nein |  |
| skip | i32 | Nein |  |
| skip_children | i32 | Nein |  |
| limit | i32 | Nein |  |
| limit_children | i32 | Nein |  |
| count_children | bool | Nein |  |
| fetch_page_for_comment_id | String | Nein |  |
| include_config | bool | Nein |  |
| count_all | bool | Nein |  |
| includei10n | bool | Nein |  |
| locale | String | Nein |  |
| modules | String | Nein |  |
| is_crawler | bool | Nein |  |
| include_notification_count | bool | Nein |  |
| as_tree | bool | Nein |  |
| max_tree_depth | i32 | Nein |  |
| use_full_translation_ids | bool | Nein |  |
| parent_id | String | Nein |  |
| search_text | String | Nein |  |
| hash_tags | Vec<String> | Nein |  |
| user_id | String | Nein |  |
| custom_config_str | String | Nein |  |
| after_comment_id | String | Nein |  |
| before_comment_id | String | Nein |  |
| question_id | String | Nein |  |
| question_value | i32 | Nein |  |

## Antwort

Gibt zurück: `GetCommentsResponseWithPresencePublicComment`

## Beispiel

[inline-code-attrs-start title = 'get_comments_public Beispiel'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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