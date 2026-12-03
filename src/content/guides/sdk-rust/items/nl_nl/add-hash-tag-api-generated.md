## Parameters

| Naam | Type | Verplicht | Beschrijving |
|------|------|----------|-------------|
| tenant_id | String | Ja |  |
| create_hash_tag_body | models::CreateHashTagBody | Nee |  |

## Response

Geeft terug: [`CreateHashTagResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/create_hash_tag_response.rs)

## Voorbeeld

[inline-code-attrs-start title = 'add_hash_tag Voorbeeld'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let params = AddHashTagParams {
    tenant_id: String::from("acme-corp-tenant"),
    create_hash_tag_body: Some(models::CreateHashTagBody {
        hash_tag: String::from("release-notes"),
    }),
};

let response: CreateHashTagResponse = add_hash_tag(&configuration, params).await?;
println!("Created hash tag: {:?}", response);
[inline-code-end]