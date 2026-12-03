## Parametry

| Nazwa | Typ | Wymagany | Opis |
|------|------|----------|-------------|
| tenant_id | String | Tak |  |
| bulk_create_hash_tags_body | models::BulkCreateHashTagsBody | Nie |  |

## Odpowiedź

Zwraca: [`BulkCreateHashTagsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/bulk_create_hash_tags_response.rs)

## Przykład

[inline-code-attrs-start title = 'Przykład add_hash_tags_bulk'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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