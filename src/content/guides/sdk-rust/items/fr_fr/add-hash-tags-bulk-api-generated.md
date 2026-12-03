## Paramètres

| Nom | Type | Requis | Description |
|------|------|----------|-------------|
| tenant_id | String | Oui |  |
| bulk_create_hash_tags_body | models::BulkCreateHashTagsBody | Non |  |

## Réponse

Renvoie : [`BulkCreateHashTagsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/bulk_create_hash_tags_response.rs)

## Exemple

[inline-code-attrs-start title = 'Exemple add_hash_tags_bulk'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let params = AddHashTagsBulkParams {
    tenant_id: String::from("acme-corp-tenant"),
    bulk_create_hash_tags_body: Some(models::BulkCreateHashTagsBody {
        tags: Some(vec![models::BulkCreateHashTagsBodyTagsInner {
            tag: String::from("rust"),
            tag_url_id: Some(String::from("rust)),
        }]),
    }),
};

let response = add_hash_tags_bulk(&configuration, params).await?;
println!("Created {} hashtags", response.results.len());
[inline-code-end]