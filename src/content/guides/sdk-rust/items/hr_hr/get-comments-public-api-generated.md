req
tenantId
urlId

## Parametri

| Naziv | Tip | Obavezno | Opis |
|------|------|----------|-------------|
| tenant_id | String | Da |  |
| url_id | String | Da |  |
| page | i32 | Ne |  |
| direction | models::SortDirections | Ne |  |
| sso | String | Ne |  |
| skip | i32 | Ne |  |
| skip_children | i32 | Ne |  |
| limit | i32 | Ne |  |
| limit_children | i32 | Ne |  |
| count_children | bool | Ne |  |
| fetch_page_for_comment_id | String | Ne |  |
| include_config | bool | Ne |  |
| count_all | bool | Ne |  |
| includei10n | bool | Ne |  |
| locale | String | Ne |  |
| modules | String | Ne |  |
| is_crawler | bool | Ne |  |
| include_notification_count | bool | Ne |  |
| as_tree | bool | Ne |  |
| max_tree_depth | i32 | Ne |  |
| use_full_translation_ids | bool | Ne |  |
| parent_id | String | Ne |  |
| search_text | String | Ne |  |
| hash_tags | Vec<String> | Ne |  |
| user_id | String | Ne |  |
| custom_config_str | String | Ne |  |
| after_comment_id | String | Ne |  |
| before_comment_id | String | Ne |  |
| question_id | String | Ne |  |
| question_value | i32 | Ne |  |

## Odgovor

Vraća: `GetCommentsResponseWithPresencePublicComment`

## Primjer

[inline-code-attrs-start title = 'get_comments_public Primjer'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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