## Parâmetros

| Nome | Tipo | Obrigatório | Descrição |
|------|------|----------|-------------|
| tenant_id | String | Sim |  |

## Resposta

Retorna: [`GetPagesApiResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_pages_api_response.rs)

## Exemplo

[inline-code-attrs-start title = 'Exemplo de get_pages'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let configuration = configuration::Configuration::default();

let params = GetPagesParams {
    tenant_id: String::from("acme-corp-tenant"),
};

let response: GetPagesApiResponse = get_pages(&configuration, params).await?;

for page in response.pages {
    println!("Page URL: {}", page.url);
    println!("Total Comments: {}", page.total_comment_count);
}
[inline-code-end]