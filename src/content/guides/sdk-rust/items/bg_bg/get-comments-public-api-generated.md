req
tenantId
urlId

## Параметри

| Име | Тип | Задължителен | Описание |
|------|------|----------|-------------|
| tenant_id | String | Да |  |
| url_id | String | Да |  |
| page | i32 | Не |  |
| direction | models::SortDirections | Не |  |
| sso | String | Не |  |
| skip | i32 | Не |  |
| skip_children | i32 | Не |  |
| limit | i32 | Не |  |
| limit_children | i32 | Не |  |
| count_children | bool | Не |  |
| fetch_page_for_comment_id | String | Не |  |
| include_config | bool | Не |  |
| count_all | bool | Не |  |
| includei10n | bool | Не |  |
| locale | String | Не |  |
| modules | String | Не |  |
| is_crawler | bool | Не |  |
| include_notification_count | bool | Не |  |
| as_tree | bool | Не |  |
| max_tree_depth | i32 | Не |  |
| use_full_translation_ids | bool | Не |  |
| parent_id | String | Не |  |
| search_text | String | Не |  |
| hash_tags | Vec<String> | Не |  |
| user_id | String | Не |  |
| custom_config_str | String | Не |  |
| after_comment_id | String | Не |  |
| before_comment_id | String | Не |  |
| question_id | String | Не |  |
| question_value | i32 | Не |  |

## Отговор

Връща: `GetCommentsResponseWithPresencePublicComment`

## Пример

[inline-code-attrs-start title = 'get_comments_public Пример'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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