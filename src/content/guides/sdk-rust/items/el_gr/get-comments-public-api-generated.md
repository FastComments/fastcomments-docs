req
tenantId
urlId

## Παράμετροι

| Όνομα | Τύπος | Απαιτείται | Περιγραφή |
|------|------|----------|-------------|
| tenant_id | String | Ναι |  |
| url_id | String | Ναι |  |
| page | i32 | Όχι |  |
| direction | models::SortDirections | Όχι |  |
| sso | String | Όχι |  |
| skip | i32 | Όχι |  |
| skip_children | i32 | Όχι |  |
| limit | i32 | Όχι |  |
| limit_children | i32 | Όχι |  |
| count_children | bool | Όχι |  |
| fetch_page_for_comment_id | String | Όχι |  |
| include_config | bool | Όχι |  |
| count_all | bool | Όχι |  |
| includei10n | bool | Όχι |  |
| locale | String | Όχι |  |
| modules | String | Όχι |  |
| is_crawler | bool | Όχι |  |
| include_notification_count | bool | Όχι |  |
| as_tree | bool | Όχι |  |
| max_tree_depth | i32 | Όχι |  |
| use_full_translation_ids | bool | Όχι |  |
| parent_id | String | Όχι |  |
| search_text | String | Όχι |  |
| hash_tags | Vec<String> | Όχι |  |
| user_id | String | Όχι |  |
| custom_config_str | String | Όχι |  |
| after_comment_id | String | Όχι |  |
| before_comment_id | String | Όχι |  |
| question_id | String | Όχι |  |
| question_value | i32 | Όχι |  |

## Απάντηση

Επιστρέφει: `GetCommentsResponseWithPresencePublicComment`

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα get_comments_public'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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