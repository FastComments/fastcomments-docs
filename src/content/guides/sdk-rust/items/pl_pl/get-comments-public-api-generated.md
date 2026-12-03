req
tenantId
urlId

## Parametry

| Nazwa | Typ | Wymagany | Opis |
|------|------|----------|-------------|
| tenant_id | String | Tak |  |
| url_id | String | Tak |  |
| page | i32 | Nie |  |
| direction | models::SortDirections | Nie |  |
| sso | String | Nie |  |
| skip | i32 | Nie |  |
| skip_children | i32 | Nie |  |
| limit | i32 | Nie |  |
| limit_children | i32 | Nie |  |
| count_children | bool | Nie |  |
| fetch_page_for_comment_id | String | Nie |  |
| include_config | bool | Nie |  |
| count_all | bool | Nie |  |
| includei10n | bool | Nie |  |
| locale | String | Nie |  |
| modules | String | Nie |  |
| is_crawler | bool | Nie |  |
| include_notification_count | bool | Nie |  |
| as_tree | bool | Nie |  |
| max_tree_depth | i32 | Nie |  |
| use_full_translation_ids | bool | Nie |  |
| parent_id | String | Nie |  |
| search_text | String | Nie |  |
| hash_tags | Vec<String> | Nie |  |
| user_id | String | Nie |  |
| custom_config_str | String | Nie |  |
| after_comment_id | String | Nie |  |
| before_comment_id | String | Nie |  |
| question_id | String | Nie |  |
| question_value | i32 | Nie |  |

## Odpowiedź

Zwraca: `GetCommentsResponseWithPresencePublicComment`

## Przykład

[inline-code-attrs-start title = 'Przykład get_comments_public'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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