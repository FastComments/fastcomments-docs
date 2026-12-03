req
tenantId
urlId

## Parametre

| Navn | Type | Påkrævet | Beskrivelse |
|------|------|----------|-------------|
| tenant_id | String | Ja |  |
| url_id | String | Ja |  |
| page | i32 | Nej |  |
| direction | models::SortDirections | Nej |  |
| sso | String | Nej |  |
| skip | i32 | Nej |  |
| skip_children | i32 | Nej |  |
| limit | i32 | Nej |  |
| limit_children | i32 | Nej |  |
| count_children | bool | Nej |  |
| fetch_page_for_comment_id | String | Nej |  |
| include_config | bool | Nej |  |
| count_all | bool | Nej |  |
| includei10n | bool | Nej |  |
| locale | String | Nej |  |
| modules | String | Nej |  |
| is_crawler | bool | Nej |  |
| include_notification_count | bool | Nej |  |
| as_tree | bool | Nej |  |
| max_tree_depth | i32 | Nej |  |
| use_full_translation_ids | bool | Nej |  |
| parent_id | String | Nej |  |
| search_text | String | Nej |  |
| hash_tags | Vec<String> | Nej |  |
| user_id | String | Nej |  |
| custom_config_str | String | Nej |  |
| after_comment_id | String | Nej |  |
| before_comment_id | String | Nej |  |
| question_id | String | Nej |  |
| question_value | i32 | Nej |  |

## Svar

Returnerer: `GetCommentsResponseWithPresencePublicComment`

## Eksempel

[inline-code-attrs-start title = 'get_comments_public Eksempel'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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