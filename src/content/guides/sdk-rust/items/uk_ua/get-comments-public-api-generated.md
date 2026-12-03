req
tenantId
urlId

## Параметри

| Назва | Тип | Обов'язковий | Опис |
|------|------|----------|-------------|
| tenant_id | String | Так |  |
| url_id | String | Так |  |
| page | i32 | Ні |  |
| direction | models::SortDirections | Ні |  |
| sso | String | Ні |  |
| skip | i32 | Ні |  |
| skip_children | i32 | Ні |  |
| limit | i32 | Ні |  |
| limit_children | i32 | Ні |  |
| count_children | bool | Ні |  |
| fetch_page_for_comment_id | String | Ні |  |
| include_config | bool | Ні |  |
| count_all | bool | Ні |  |
| includei10n | bool | Ні |  |
| locale | String | Ні |  |
| modules | String | Ні |  |
| is_crawler | bool | Ні |  |
| include_notification_count | bool | Ні |  |
| as_tree | bool | Ні |  |
| max_tree_depth | i32 | Ні |  |
| use_full_translation_ids | bool | Ні |  |
| parent_id | String | Ні |  |
| search_text | String | Ні |  |
| hash_tags | Vec<String> | Ні |  |
| user_id | String | Ні |  |
| custom_config_str | String | Ні |  |
| after_comment_id | String | Ні |  |
| before_comment_id | String | Ні |  |
| question_id | String | Ні |  |
| question_value | i32 | Ні |  |

## Відповідь

Повертає: `GetCommentsResponseWithPresencePublicComment`

## Приклад

[inline-code-attrs-start title = 'Приклад get_comments_public'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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