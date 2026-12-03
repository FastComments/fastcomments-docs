req
tenantId
urlId

## Parâmetros

| Nome | Tipo | Obrigatório | Descrição |
|------|------|----------|-------------|
| tenant_id | String | Sim |  |
| url_id | String | Sim |  |
| page | i32 | Não |  |
| direction | models::SortDirections | Não |  |
| sso | String | Não |  |
| skip | i32 | Não |  |
| skip_children | i32 | Não |  |
| limit | i32 | Não |  |
| limit_children | i32 | Não |  |
| count_children | bool | Não |  |
| fetch_page_for_comment_id | String | Não |  |
| include_config | bool | Não |  |
| count_all | bool | Não |  |
| includei10n | bool | Não |  |
| locale | String | Não |  |
| modules | String | Não |  |
| is_crawler | bool | Não |  |
| include_notification_count | bool | Não |  |
| as_tree | bool | Não |  |
| max_tree_depth | i32 | Não |  |
| use_full_translation_ids | bool | Não |  |
| parent_id | String | Não |  |
| search_text | String | Não |  |
| hash_tags | Vec<String> | Não |  |
| user_id | String | Não |  |
| custom_config_str | String | Não |  |
| after_comment_id | String | Não |  |
| before_comment_id | String | Não |  |
| question_id | String | Não |  |
| question_value | i32 | Não |  |

## Resposta

Retorna: `GetCommentsResponseWithPresencePublicComment`

## Exemplo

[inline-code-attrs-start title = 'Exemplo de get_comments_public'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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