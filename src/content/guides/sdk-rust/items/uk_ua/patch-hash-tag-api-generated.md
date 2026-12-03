## Параметри

| Назва | Тип | Обов'язковий | Опис |
|------|------|----------|-------------|
| tenant_id | String | Так |  |
| tag | String | Так |  |
| update_hash_tag_body | models::UpdateHashTagBody | Ні |  |

## Відповідь

Повертає: [`UpdateHashTagResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/update_hash_tag_response.rs)

## Приклад

[inline-code-attrs-start title = 'Приклад patch_hash_tag'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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