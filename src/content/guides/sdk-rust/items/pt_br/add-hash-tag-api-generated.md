## Parâmetros

| Nome | Tipo | Obrigatório | Descrição |
|------|------|----------|-------------|
| tenant_id | String | Sim |  |
| create_hash_tag_body | models::CreateHashTagBody | Não |  |

## Resposta

Retorna: [`CreateHashTagResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/create_hash_tag_response.rs)

## Exemplo

[inline-code-attrs-start title = 'Exemplo de add_hash_tag'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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