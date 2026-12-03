## Параметри

| Име | Тип | Задължителен | Описание |
|------|------|----------|-------------|
| tenant_id | String | Да |  |
| tag | String | Да |  |
| update_hash_tag_body | models::UpdateHashTagBody | Не |  |

## Отговор

Връща: [`UpdateHashTagResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/update_hash_tag_response.rs)

## Пример

[inline-code-attrs-start title = 'patch_hash_tag Пример'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let params = PatchHashTagParams {
    tenant_id: "acme-corp-tenant".to_string(),
    tag: "product-updates".to_string(),
    update_hash_tag_body: Some(models::UpdateHashTagBody {
        new_tag: Some("release-notes".to_string()),
        ..Default::default()
    }),
};

let response = patch_hash_tag(&configuration, params).await?;

println!("Updated hash tag: {:?}", response);
[inline-code-end]